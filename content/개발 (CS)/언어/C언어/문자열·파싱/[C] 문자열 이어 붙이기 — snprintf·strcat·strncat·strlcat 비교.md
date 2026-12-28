---
title: "문자열 이어 붙이기 — snprintf·strcat·strncat·strlcat 비교"
description: "고정 크기 버퍼 뒤에 문자열을 이어 붙일 때 어떤 함수를 써야 하는지, 크기 인자의 뜻과 잘림 처리가 어떻게 다른지 정리한다."
tags: [학습, 개발-CS, 언어, C언어, 문자열, strlcat, strncat, strcat, snprintf, 버퍼오버플로]
created: 2026-12-28
modified: 2026-12-28
---

# 문자열 이어 붙이기 — snprintf·strcat·strncat·strlcat 비교

> [!TIP] 결론
> **고정 크기 버퍼에 이어 붙일 때는 `strlcat(dst, src, 버퍼 전체 크기)`가 가장 틀리기 어렵다.**
> 단, 항목이 중간에 잘리면 안 되는 목록은 `strlcat`을 써도 **붙이기 전에 길이를 확인해야 한다.**

## 0. 배경

쉼표로 이은 목록(`"a,b,c"`)을 버퍼에 만들면서 `snprintf(buf + len, size - len, ...)`로 이어 붙였다가, 코드리뷰에서 "이어 붙이는 함수를 두고 왜 이렇게 쓰나"라는 지적을 받았다. 동작은 맞았지만, 읽는 사람이 위치와 남은 크기를 매번 계산해야 했다.

## 1. 네 가지 비교

**가장 큰 차이는 크기 인자의 뜻이다.**

| 함수 | 크기 인자 | `'\0'` | 넘칠 때 | 표준 |
| --- | --- | --- | --- | --- |
| `strcat(dst, src)` | 없음 | 붙음 | **버퍼를 넘어 쓴다** | C 표준 |
| `strncat(dst, src, n)` | **덧붙일 최대 글자 수** (`'\0'` 제외) | 항상 붙음 | `n`을 잘못 주면 넘친다 | C 표준 |
| `snprintf(dst + len, size - len, ...)` | **남은 크기** | 항상 붙음 (크기가 0이 아니면) | 잘린다 | C99 |
| `strlcat(dst, src, size)` | **버퍼 전체 크기** | 항상 붙음 (아래 주의 참고) | 잘린다 | 비표준 (BSD 유래) |

같은 일을 하는 코드를 나란히 쓰면 차이가 보인다.

```c
char buf[8] = "abc";

strncat(buf, "defgh", sizeof(buf) - strlen(buf) - 1);              /* 남은 자리를 직접 계산, -1도 필요 */

size_t len = strlen(buf);
snprintf(buf + len, sizeof(buf) - len, "%s", "defgh");             /* 위치와 남은 크기를 둘 다 계산 */

strlcat(buf, "defgh", sizeof(buf));                                /* 전체 크기만 넘긴다 */
```

`"abc"`에서 시작해 셋 중 하나를 실행하면 결과는 모두 `"abcdefg"`다. 7글자와 `'\0'`이 들어가고 `h`는 잘린다.

> [!WARNING] `strncat(buf, src, sizeof(buf))`는 틀린 코드다
> `n`은 버퍼 크기가 아니다. `buf`에 이미 글자가 있으면 그만큼 넘친다. `sizeof(buf) - strlen(buf) - 1`이 맞다.

## 2. strlcat이 하는 일

1. `dst`에서 `'\0'`을 찾는다.
2. 그 자리부터 `src`를 복사한다. 전체가 `size - 1`글자를 넘지 않게 멈춘다.
3. 끝에 `'\0'`을 붙인다.
4. **만들려고 했던 전체 길이**를 돌려준다.

잘렸는지는 반환값으로 안다.

```c
if (strlcat(buf, src, sizeof(buf)) >= sizeof(buf)) {
    /* 잘렸다 */
}
```

위 예에서는 `3 + 5 = 8`을 돌려주고, 버퍼 크기 8 이상이므로 잘린 것이다.

> [!NOTE] `snprintf`의 반환값과 비교하는 대상이 다르다
> 이어 붙이는 `snprintf`는 **이번에 쓰려던 길이**를 돌려주므로 남은 크기(`sizeof(buf) - len`)와 비교한다. `strlcat`은 **앞부분까지 합친 길이**를 돌려주므로 버퍼 전체 크기와 비교한다.

**주의:** `dst`에 처음부터 `'\0'`이 없으면 `strlcat`은 아무것도 붙이지 않는다. 처음 쓰기 전에 `buf[0] = '\0'`이 필요하다.

## 3. 자주 틀리는 것

### 3.1 포인터에 `sizeof`를 쓴다

```c
void add_item(char *pc_list, const char *pc_item)
{
    strlcat(pc_list, pc_item, sizeof(pc_list));   /* ✗ 버퍼 크기가 아니라 포인터 크기(64비트에서 8) */
}
```

배열을 함수에 넘기면 포인터가 된다. 배열이 여러 개라 `char *pc = 조건 ? st.a : st.b;`처럼 골라 쓸 때도 마찬가지다. **크기를 인자나 매크로로 함께 넘긴다.**

```c
void add_item(char *pc_list, size_t size, const char *pc_item)
{
    strlcat(pc_list, pc_item, size);              /* ○ */
}
```

컴파일 오류가 나지 않고, 7글자까지는 정상처럼 보여서 찾기 어렵다.

### 3.2 `sizeof("문자열")`과 `strlen("문자열")`을 섞는다

| 식 | 값 | 뜻 |
| --- | --- | --- |
| `strlen(", ...")` | 5 | 글자 수 |
| `sizeof(", ...")` | 6 | 글자 수 + `'\0'` |

길이를 잴 때 `'\0'`을 한 번만 더하면 된다. `sizeof`를 썼다면 이미 들어 있다.

## 4. 목록을 만들 때는 길이 검사가 따로 필요하다

`strlcat`은 **버퍼는 지키지만 내용은 지키지 않는다.** 자리가 모자라면 항목이 중간에서 잘려 다른 값처럼 보인다. 항목을 통째로 넣거나 아예 넣지 않으려면 먼저 잰다.

```c
#define OMIT_MARK ", ..."

/* 호출할 때마다 항목 하나를 붙인다. 자리가 없으면 ", ..."로 끝낸다. */
void add_item(char *pc_list, size_t size, const char *pc_item)
{
    size_t len = strlen(pc_list);

    if (strstr(pc_list, OMIT_MARK) != NULL) {
        return;                                    /* 이미 생략 표시를 했다 */
    }

    /* 항목을 넣은 뒤에도 생략 표시와 '\0'이 들어갈 자리가 남는가 */
    if (len + 1 + strlen(pc_item) + sizeof(OMIT_MARK) > size) {
        strlcat(pc_list, OMIT_MARK, size);
        return;
    }

    if (len > 0) {
        strlcat(pc_list, ",", size);
    }
    strlcat(pc_list, pc_item, size);
}
```

**생략 표시를 붙일 때 넘치지 않는 이유:** 항목을 넣을 때마다 생략 표시 자리를 남겨 두었기 때문이다. 나중에 자리가 없다고 판단해도 `", ..."`은 항상 들어간다.

**그럼 `strcat`을 써도 되지 않나?** 위 검사가 맞으면 넘치지 않는다. 그래도 `strlcat`을 쓰는 이유는, 나중에 누가 검사식을 잘못 고쳐도 버퍼를 넘어 쓰지 않기 때문이다. 검사는 **내용**을 지키고, `strlcat`은 **메모리**를 지킨다.

## 5. 무엇을 쓸까

| 상황 | 선택 |
| --- | --- |
| 문자열을 뒤에 이어 붙인다 | `strlcat` |
| `strlcat`이 없는 환경이다 | `strncat(dst, src, size - strlen(dst) - 1)` |
| 숫자 등을 형식에 맞춰 한 번에 만든다 | `snprintf` |
| 형식에 맞춘 것을 목록에 붙인다 | `snprintf`로 항목을 만들고 `strlcat`으로 붙인다 |

- **사용 환경:** `strlcat`은 C 표준이 아니다. glibc에는 2.38부터 들어왔고, 그 전에는 `libbsd`나 프로젝트의 공용 라이브러리에서 제공하는지 확인한다.
- **성능:** `strcat` 계열은 매번 끝을 찾으려고 처음부터 읽는다. 1KB 정도의 목록이면 문제없지만, 아주 긴 문자열을 반복해서 붙인다면 끝 위치를 기억해 두는 방식이 낫다.

## 관련 문서

- [snprintf와 sscanf — 문자열 조립과 파싱의 차이](개발%20%28CS%29/언어/C언어/문자열·파싱/[C]%20snprintf와%20sscanf%20—%20문자열%20조립과%20파싱의%20차이.md)
- [문자열 배열 재대입과 복사 — strncpy·snprintf·sscanf 비교](개발%20%28CS%29/언어/C언어/문자열·파싱/[C]%20문자열%20배열%20재대입과%20복사%20—%20strncpy·snprintf·sscanf%20비교.md)
- [문자열 버퍼 초기화 — memset과 첫 글자 '\0'의 차이](개발%20%28CS%29/언어/C언어/문자열·파싱/[C]%20문자열%20버퍼%20초기화%20—%20memset과%20첫%20글자%20NUL의%20차이.md)
