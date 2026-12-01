# 2026-12-01 Windows 에서 올린 글꼴만 거절됐다 - 브라우저는 형식을 모르는 파일을 octet-stream 으로 보냈다

> 태그: #트러블슈팅 #파일업로드 #MIME #Chrome #Windows #SpringBoot

## 무엇을 / 왜

사진 키오스크 플랫폼의 관리자 웹빌더에서는 매장이 키오스크 화면에 쓸 그림·소리·글꼴 파일을 올릴 수 있습니다. 이번에 글자 부품마다 글꼴을 고르는 기능과 한글 글꼴 자리를 넣었고, 바뀐 화면으로 고객 설명서 그림을 다시 찍었습니다. 그림 찍기는 에이전트에 맡겼는데, 결과 보고에 글꼴만 올라가지 않는다는 내용이 있었습니다.

Windows 의 Chrome 에서 TTF 글꼴을 올리면 "올릴 수 없는 파일 형식입니다"로 거절됐습니다. 이상한 점이 하나 있었습니다. 같은 글꼴 파일을 디자인 ZIP 에 넣어 한꺼번에 가져오면 문제없이 들어갔습니다. 파일은 멀쩡한데, 올리는 길에 따라 결과가 달랐습니다.

## 어떻게 풀었나

### 두 길이 서로 다른 값을 보고 있었다

서버 코드를 따라가 보니 두 길이 파일 형식을 정하는 방법이 달랐습니다.

- **ZIP 가져오기:** ZIP 안 파일 이름의 확장자(.ttf)로 형식을 정했습니다.
- **화면에서 하나씩 올리기:** 브라우저가 요청에 적어 보낸 형식(Content-Type)만 보고, 받을 수 있는 형식 목록(font/ttf, font/otf …)에 없으면 거절했습니다.

올리는 요청을 확인해 보니 글꼴 파일의 형식 칸에 font/ttf 가 아니라 `application/octet-stream` 이 적혀 있었습니다. "무엇인지 모르는 바이너리"라는 뜻의 값입니다. 목록에 없는 값이라, 서버는 파일 내용을 읽어 보기도 전에 거절하고 있었습니다.

### 브라우저는 파일 내용을 읽지 않고 형식을 짐작했다

찾아보니 브라우저가 적는 파일 형식은 파일 내용을 읽어서 정한 값이 아니라 확장자를 보고 짐작한 값이라는 걸 알게 됐습니다. 흔하지 않은 확장자는 빈 값이 되고, Windows 에서는 레지스트리 같은 PC 설정에 따라 값이 달라질 수 있었습니다. 그리고 폼으로 파일을 보낼 때 형식이 비어 있으면, 그 자리에는 `application/octet-stream` 이 실려 갔습니다.

작업하던 PC 의 레지스트리를 확인해 보니 `.png` 에는 `image/png` 가 등록돼 있었지만 `.ttf`·`.otf`·`.woff2` 에는 형식 등록이 없었습니다. 그림은 잘 올라가고 글꼴만 막혔던 이유가 여기 있었습니다.

### 형식을 모를 때만 확장자로 정했다

브라우저가 적은 값을 아예 무시하고 확장자만 믿게 바꾸면, 형식이 분명히 다르게 적혀 온 파일(예: `text/html` 인데 이름만 `.ttf`)도 이름만 보고 통과시킬 수 있었습니다. 그래서 범위를 좁혔습니다.

1. 브라우저가 적은 형식이 비었거나 `application/octet-stream` 처럼 "모름"을 뜻하는 값일 때만 확장자로 형식을 정했습니다. ZIP 가져오기와 같은 규칙으로 맞춘 것입니다.
2. 형식이 분명하게 적혀 오면 그대로 썼습니다. `text/html` 로 온 파일은 이름이 `.ttf` 여도 거절되게 두었습니다.
3. 원래 있던 내용 검사도 그대로 두었습니다. 형식을 어떻게 정했든 파일 앞부분 바이트를 읽어 진짜 글꼴(TrueType·OpenType·WOFF2)인지 다시 보고, 아니면 사유와 함께 거절하게 했습니다.

서버만 바뀌어서 키오스크 프로그램은 다시 만들지 않았고, 새 판을 처음부터 따라가는 QA 가 글꼴 단계에서 막히지 않게 바로 반영했습니다.

## 코드로 보기 (개념 재현)

이름은 설명용 더미입니다.

```java
import java.util.Locale;
import java.util.Map;
import java.util.Set;

class FontUploadGate {

    // 받을 수 있는 형식 -> 종류 (일부)
    static final Map<String, String> ACCEPTED_TYPES = Map.of(
            "image/png", "IMAGE",
            "font/ttf", "FONT",
            "font/otf", "FONT");

    // 브라우저가 형식을 모를 때 적어 보내는 값 (빈 값 포함)
    static final Set<String> UNKNOWN_TYPES = Set.of("", "application/octet-stream");

    // 고치기 전: 브라우저가 적은 값만 봤다
    static String kindBefore(String sentType) {
        return ACCEPTED_TYPES.get(baseType(sentType));   // octet-stream -> null -> "올릴 수 없는 형식"
    }

    // 고친 뒤: 모를 때만 확장자로 정하고, 분명하게 적혀 온 값은 그대로 쓴다
    static String kindAfter(String sentType, String fileName) {
        String type = baseType(sentType);
        if (UNKNOWN_TYPES.contains(type)) {
            String fromName = typeFromExtension(fileName);
            if (fromName != null) type = fromName;
        }
        return ACCEPTED_TYPES.get(type);                 // 통과해도 뒤에서 내용 검사를 한 번 더 한다
    }

    // "font/ttf; charset=binary" 같은 꼬리를 떼고 소문자로
    static String baseType(String value) {
        return value == null ? "" : value.split(";", 2)[0].trim().toLowerCase(Locale.ROOT);
    }

    static String typeFromExtension(String fileName) {
        String lower = fileName.toLowerCase(Locale.ROOT);
        if (lower.endsWith(".ttf")) return "font/ttf";
        if (lower.endsWith(".otf")) return "font/otf";
        if (lower.endsWith(".png")) return "image/png";
        return null;
    }

    // 내용 검사: 글꼴은 앞 4바이트가 정해져 있다 (TrueType 00 01 00 00, OpenType "OTTO")
    static boolean looksLikeFont(byte[] leadingBytes) {
        if (leadingBytes.length < 4) return false;
        boolean trueType = leadingBytes[0] == 0x00 && leadingBytes[1] == 0x01
                && leadingBytes[2] == 0x00 && leadingBytes[3] == 0x00;
        boolean openType = leadingBytes[0] == 'O' && leadingBytes[1] == 'T'
                && leadingBytes[2] == 'T' && leadingBytes[3] == 'O';
        return trueType || openType;
    }
}
```

```java
FontUploadGate.kindBefore("application/octet-stream");                // null   - Windows 에서 올린 .ttf 가 여기서 막혔다
FontUploadGate.kindAfter("application/octet-stream", "MyFont.ttf");   // "FONT"
FontUploadGate.kindAfter("", "Title.OTF");                            // "FONT" - 빈 값도 모름으로 본다
FontUploadGate.kindAfter("text/html", "page.ttf");                    // null   - 분명한 형식은 확장자로 덮지 않는다
FontUploadGate.kindAfter("application/octet-stream", "setup.exe");    // null   - 확장자로도 모르면 그대로 거절
```

## 💡 배운 것

- **브라우저가 적어 보내는 파일 형식은 확장자로 짐작한 값이었습니다.** PC 설정에 따라 비기도 하고, 형식을 모르면 `application/octet-stream` 으로 왔습니다. 이 값만으로 거르면 멀쩡한 파일도 막힌다는 걸 배웠습니다.
- **선언된 형식은 믿을 근거도, 거를 근거도 아니었습니다.** 이 값을 믿고 통과시키면 위험하다는 건 [2026-07-15 글](../새기술/2026-07-15-업로드-파일-내용으로-검증.md)에서 배웠는데, 이번에는 같은 값을 믿고 거절해서 문제가 났습니다. 진짜 기준은 파일 내용이라는 걸 다시 배웠습니다.
- **같은 파일이 들어오는 길이 둘이면 판정 규칙도 하나여야 했습니다.** ZIP 길은 확장자를, 화면 길은 브라우저 값을 봐서 한쪽에서만 문제가 났습니다.

## 소감

파일 형식은 늘 제대로 적혀 온다고 가정했던 것 같습니다. 그 가정은 PC 마다 다른 레지스트리 앞에서 쉽게 깨졌습니다. 설명서 그림을 찍다가 먼저 걸린 덕분에 QA 보다 앞서 고칠 수 있었습니다. 앞으로 파일을 받는 기능은 브라우저가 적는 값이 비어 있거나 엉뚱한 경우도 시험에 넣으려고 합니다.
