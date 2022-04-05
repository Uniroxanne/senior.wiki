Welcome to the senior wiki!

마크다운 사용법: <https://gist.github.com/ihoneymon/652be052a0727ad59601>

***

소켓 주소 구조체(Socket Address Structure) -> 소켓의 주소 정보를 담고 있다

```C++
//책에 있는거
struct sockadder {
    u_short sa_family;
    char sa_data[14];
};
typedef struct sockaddr SOCKADDR;
```

```C++
//더 간단한거
typedef struct sockaddr {
    u_short sa_family;
    char sa_data[14];
} SOCKADDR;
```

typedef?

자료형의 별칭을 만드는 방법

struct?
