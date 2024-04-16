# Convert
```c
int ft_atoi(const char *str);
```
- see `man atoi`
- see `man strtol`

# Allocation
```c
void *ft_calloc(size_t count, size_t size);
char *ft_strdup(const char *s1);
```
- `malloc`: 크기 만큼 메모리를 할당만 함 (쓰레기값 존재)
- `calloc`: 크기 만큼 메모리를 할당하고 0으로 채움
- `strdup`: 문자열의 길이만큼 할당하고 문자열로 채움

# Initialize
```c
void ft_bzero(void *s, size_t n);
void *ft_memset(void *b, int c, size_t len);
```
- `bzero`: 데이터를 n만큼 `0x00` 으로 채움
- `memset` : 데이터를 n만큼 `(char)c`로 채움
  | char | memset                       | str[0] str[1] str[2] str[3]           | *(int*)str  |
  | ---- | ---------------------------- | ------------------------------------- | ----------- |
  | 0    | `memset(str, 0x00000000, 4)` | `00000000 00000000 00000000 00000000` | 0           |
  | 127  | `memset(str, 0x0000007f, 4)` | `0000007f 0000007f 0000007f 0000007f` | 2139062143  |
  | 128  | `memset(str, 0x00000080, 4)` | `ffffff80 ffffff80 ffffff80 ffffff80` | -2139062144 |
  | 255  | `memset(str, 0x000000ff, 4)` | `ffffffff ffffffff ffffffff ffffffff` | -1          |
  | 256  | `memset(str, 0x00000100, 4)` | `00000000 00000000 00000000 00000000` | 0           |
  - 정수 승격(integer promotion)에 의해서 `char` -> `int` 로 형변환되어 계산되므로 음수는 `ff...`로 채워진다.

# Copy
- 메모리 복사 시, `NULL` 문자 상관없이 길이만큼 복사함
- 문자열 복사 시, `NULL` 문자까지 복사하거나 길이만큼 복사함
```c
void   *ft_memcpy(void *dst, const void *src, size_t n);     // unsafe, overlap if dst >= src
void   *ft_memmove(void *dst, const void *src, size_t len);  // safe, no overlap
size_t ft_strlcpy(char *dst, const char *src, size_t dstsize);
size_t ft_strlcat(char *dst, const char *src, size_t dstsize);
```
- `memcpy`: src 부터 n만큼 dst 에 복사. dst >= src 인 경우 오버랩핑 발생
- `memmove`: src 부터 n만큼 dst 에 복사. 오버랩핑없이 안전한 복사 가능
- `strlcpy`: 원본에 새 문자열 덮어쓰기 (전체 길이는 최대 dstsize를 넘지 않음)
- `strlcat`: 원본에 새 문자열 이어쓰기 (전체 길이는 최대 dstsize를 넘지 않음)

# Search
```c
void *ft_memchr(const void *s, int c, size_t n);
char *ft_strchr(const char *s, int c);
char *ft_strrchr(const char *s, int c);
char *ft_strnstr(const char *haystack, const char *needle, size_t len);
```
- `memchr` : 메모리에서 특정 바이트를 찾고 주소 반환 (메모리는 0x00이 있어도 사이즈만큼 비교함)
- `strchr` : 문자열 앞에서 부터 특정 문자를 찾고 해당 주소 반환 (문자열은 0x00까지만 비교함)
- `strrchr` : 문자열 뒤에서 부터 특정 문자를 찾고 해당 주소 반환 (문자열은 0x00까지만 비교함)
- `strnstr `: 문자열1에서 문자열2를 찾아서 위치 반환 (문자열1은 len 위치에 NULL이 있는 것처럼 동작함)

# Compare
```c
int ft_memcmp(const void *s1, const void *s2, size_t n);
int ft_strncmp(const char *s1, const char *s2, size_t n);
```
- `memcmp` : 메모리1과 메모리2를 n만큼 비교 (메모리 1에서 NULL을 만나도 동작함)
- `strncmp` : 문자열1과 문자열2를 n 만큼 비교 (메모리 1에서 NULL을 만나면 0 반환)

# ETC
```c
int    ft_isalpha(int c);
int    ft_isdigit(int c);
int    ft_isalnum(int c);
int    ft_isascii(int c);
int    ft_isprint(int c);
int    ft_toupper(int c);
int    ft_tolower(int c);

size_t ft_strlen(const char *s);
```