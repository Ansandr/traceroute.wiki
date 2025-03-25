# Зміст

- [OSI модель](#osi-модель)
- [ICMP пакет](#icmp-пакет)
- [RAW сокет](#raw-сокет)
- [Принцип роботи ping](#принцип-роботи-ping)
  - [Чексума](#чексума)
  - [Формування заголовку](#формування-заголовку)
- [Принцип роботи traceroute](#принцип-роботи-traceroute)
- [Структура програми](#структура-програми)
  - [Розрахунок часу затримки (RTT)](#розрахунок-часу-затримки-rtt)
  - [Розв'язання hostname <-> IP](#розвязання-hostname---ip)
  - [Обробка вхідних опцій](#обробка-вхідних-опцій)
  - [Функція запиту](#функція-запиту)
  - [Функція отримання відповіді](#отримання-відповіді)
- [Загальний алгоритм програми](#алгоритм-програми)



---

# OSI модель

| Рівень | Тип даних | Функції | Протоколи |
|--------|------------|------------------------------|----------------|
| 7. Прикладний | Дані | Доступ до мережевих служб | HTTP, FTP |
| 6. Представлення | Дані | Представлення і шифрування даних | ASCII |
| 5. Сеансовий | Дані | Управління сеансом зв'язку | RPC, PAP |
| 4. Транспортний | Сегменти / Датаграми | Пряма взаємодія між кінцевими точками та надійність | TCP, UDP, SCTP, Порти |
| 3. Мережевий | Пакети | Визначення маршруту і логічна адресація | IP, IPv6, ICMP |
| 2. Канальний | Біти / Кадри | Фізична адресація | Ethernet, ARP, Мережева карта |
| 1. Фізичний | Біти | Робота з середовищем передачі, сигналами і двійковими даними | USB, RJ |

# RAW сокет

RAW-сокет дозволяє додаткам працювати безпосередньо з мережевими пакетами без обробки транспортним рівнем. Він використовується для створення інструментів діагностики мережі, таких як `ping` і `traceroute`. У коді створення RAW-сокета виконується через:
```cpp
sock = socket(AF_INET, SOCK_RAW, IPPROTO_ICMP);
```
Це створює сокет, який може надсилати ICMP-пакети.

# ICMP пакет

## Формування заголовку
Після створення RAW-сокета необхідно вручну заповнити заголовок ICMP-пакета. Склад: код, ідентифікатор, номера послідовності та контрольна сума:
```cpp
icmp_header.type = ICMP_ECHO;
icmp_header.code = 0;
icmp_header.checksum = 0;
icmp_header.un.echo.id = getpid();
icmp_header.un.echo.sequence = i;
icmp_header.checksum = checksum(&icmp_header, sizeof(struct icmphdr));
```

## Чексума

Контрольна сума ICMP пакета обчислюється за алгоритмом:
```cpp
uint16_t checksum(void *b, int32_t len) {
    uint16_t *buf = (uint16_t *)b;
    uint32_t sum = 0;
    while (len > 1) {
        sum += *buf++;
        len -= 2;
    }
    if (len == 1) {
        uint16_t oddbyte = 0;
        *((u_char *) &oddbyte) = *(u_char *) buf;
        sum += oddbyte;
    }
    sum = (sum >> 16) + (sum & 0xFFFF);
    sum += (sum >> 16);
    return (uint16_t)(~sum);
}
```

# Принцип роботи ping

`ping` надсилає ICMP Echo Request пакети на цільовий хост і очікує ICMP Echo Reply. Використовується для перевірки доступності вузла та вимірювання часу відповіді.

# Принцип роботи traceroute

`traceroute` визначає маршрут до вузла, поступово збільшуючи TTL.

При відправці самого пакета, його TTL зменшується, проходячи кожен вузол мережі.
Якщо відправити пакет з TTL 1, він дійде до першого вузла - роутера та поверне відповідь, з якої можна отримати IP-адресу.
Кожного разу TTL збільшується, і відправляється новий пакет, поки не буде досягнуто цільового вузла.

# Структура програми

## Розрахунок часу затримки (RTT)

RTT (Round Trip Time) — це час відправки пакета і отримання відповіді:
```cpp
struct timeval start, end;
gettimeofday(&start, NULL);
// ... Відправка та очікування відповіді
gettimeofday(&end, NULL);
double rtt = (end.tv_sec - start.tv_sec) * 1000.0 + (end.tv_usec - start.tv_usec) / 1000.0;
```

## Розв'язання hostname <-> IP

Функція `gethostbyaddr` дозволяє визначити доменне ім'я за IP-адресою:
```cpp
// ...
struct sockaddr_in from_addr
hostent *hp = gethostbyaddr((void*) &sockaddr_in.sin_addr.s_addr, sizeof(sockaddr_in.sin_addr.s_addr), AF_INET);
if (hp == nullptr) {
    herror("gethostbyaddr"); // Вивід помилки
    exit(1);
}
string domain = string(hp->h_name));
// ...
```

Функція `gethostbyname` дозволяє визначити IP-адресу за доменним ім'ям:
```cpp
// ...
struct hostent *he = gethostbyname(hostname);
if (he == nullptr) {
    herror("gethostbyname");
    exit(1);
}
// ...
char* ip = strdup(inet_ntoa(*(struct in_addr *)he->h_addr));
```

## Обробка вхідних опцій

Програма використовує функцію getopt для обробки аргументів командного рядка. Основні параметри:
```cpp
while ((op = getopt(argc, argv, "h:")) != EOF) {
    switch (op) {
        case 'h':
            max_hops = str2val(optarg, "max hops", 1, 255);
            break;
        default:
            usage();
    }
}
```

## Функція запиту

Алгоритм відправки ICMP пакета:
1. Заповнення заголовка ICMP
2. Встановлення TTL для поточного хопа
3. Відправка пакета через RAW-сокет

```cpp
// Заповнення ICMP заголовка
struct icmphdr icmp_header;
icmp_header.type = ICMP_ECHO;  // Тип пакета - Echo Request
icmp_header.code = 0;          // Код для Echo Request
icmp_header.checksum = 0;      // Спочатку обнуляємо контрольну суму
icmp_header.un.echo.id = getpid(); // Ідентифікатор - ID процесу
icmp_header.un.echo.sequence = i;  // Номер послідовності
icmp_header.checksum = checksum(&icmp_header, sizeof(struct icmphdr));

// Встановлення TTL
int ttl = i + 1;
setsockopt(sock, IPPROTO_IP, IP_TTL, &ttl, sizeof(ttl));

// Відправка пакета
sendto(sock, &icmp_header, sizeof(icmp_header), 0,
      (struct sockaddr *) &to_addr, socklen_t(sizeof(to_addr)));
```

struct icmphdr - структура заголовка ICMP (#include <netinet/ip_icmp.h>)

## Отримання відповіді

Алгоритм отримання відповіді:
1. Очікування відповіді з таймаутом
2. Читання IP заголовка відповіді

```cpp
// Очікування відповіді з таймаутом
struct timeval tv;
tv.tv_sec = respone_timeout;
tv.tv_usec = 0;
setsockopt(sock, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));

// Читання відповіді
recv(sock, &ip_response_header, sizeof(ip_response_header), 0);
```

struct iphdr - структура IP заголовка  
struct timeval - для вимірювання часу 
struct hostent - інформація про хост 

# Алгоритм програми

## 1. Ініціалізація:
- Парсинг аргументів командного рядка
- Отримання IP адреси цільового хоста
- Відкриття RAW-сокета для ICMP

## 2. Трасування маршруту:

Для кожного TTL від 1 до `max_hops`:
1. Формування ICMP Echo Request з поточним TTL
2. Відправка пакета та фіксація часу
3. Очікування відповіді з таймаутом
4. Аналіз отриманої відповіді:
   - Визначення IP та доменного імені проміжного вузла
   - Розрахунок часу RTT
5. Вивід інформації про хоп
6. Якщо досягнуто цільовий хост - завершення

## 3. Завершення роботи:
- Вивід підсумкової інформації
- Закриття сокета