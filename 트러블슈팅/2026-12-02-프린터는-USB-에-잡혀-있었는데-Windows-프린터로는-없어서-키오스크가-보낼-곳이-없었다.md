# 2026-12-02 프린터는 USB 에 잡혀 있었는데, Windows 프린터로는 없어서 키오스크가 보낼 곳이 없었다

> 태그: #트러블슈팅 #프린터 #Windows #USB #SDK #CSharp

## 무엇을 / 왜

사진 키오스크에 새 포토 프린터(신포니아 CHC-S2245)를 붙였는데 사진이 나오지 않았습니다. 제조사 SDK 가 두 묶음 받아져 있었고, 처음 부탁은 "SDK 로 출력이 안 되니 두 SDK 를 비교하고 어느 DLL 이 최신인지 봐 달라"였습니다.

비교해 보니 2024 년에 나온 C# SDK 가 2021 년 C SDK 보다 새것이었습니다. 그런데 그보다 중요한 걸 찾았습니다. 키오스크 프로그램은 이 SDK 를 아예 쓰고 있지 않았습니다.

## 어떻게 풀었나

### 키오스크는 Windows 프린터로 인쇄하고 있었다

키오스크의 장치 프로그램은 SDK 를 부르지 않고, Windows 에 설치된 프린터(인쇄 대기열)를 이름으로 찾아 드라이버로 인쇄하고 있었습니다. [2026-10-30 글](2026-10-30-프린터-이름의-한글이-깨져-있는-프린터를-없다고-했다.md)에서 다룬 다른 포토 프린터 때와 같은 길입니다. 그러니 Windows 에 "Sinfonia CHC-S2245" 라는 프린터가 있어야 인쇄가 됐습니다.

그 키오스크는 원격으로 붙어 있는 실제 매장 기계라 제가 직접 들어갈 수 없었습니다. 그래서 설정을 바꾸지 않고 읽기만 하는 점검 명령을 만들어 그 PC 에서 돌려 달라고 했습니다. 설치된 프린터, 프린터 드라이버, USB 에 보이는 장치, 용지 목록, 대기열, 장치 프로그램 기록을 한 번에 모으는 명령이었습니다.

결과는 분명했습니다.

- USB 장치 목록에는 프린터가 USB 포트에 정상(OK)으로 잡혀 있었습니다.
- 그런데 Windows 프린터 목록에는 다른 포토 프린터와 PDF·XPS·팩스 같은 가상 프린터뿐이었고, 신포니아 드라이버도 없었습니다.

장치는 연결돼 있었지만, Windows 가 그 장치로 인쇄할 길(대기열)은 없었던 것입니다. 드라이버로 인쇄하는 키오스크는 보낼 곳이 없었습니다.

### 우리 코드를 고치기 전에 예제 프로그램으로 프린터부터 확인했다

원인이 프린터인지 우리 프로그램인지 먼저 가르려고, SDK 에 든 제조사 예제 프로그램을 그 키오스크에서 돌려 봤습니다. 예제는 프린터를 찾고 상태(준비됨, 리본 잔량, 오류 코드 0)까지 읽었는데 처음에는 인쇄가 나오지 않았습니다. 화면을 보니 예제 프로그램 자체의 작업 대기열이 '일시정지'로 되어 있었고, [Run] 을 누르자 사진이 나왔습니다.

이걸로 프린터와 SDK 는 정상이고, 우리 프로그램에 SDK 로 보내는 길이 없을 뿐이라는 게 분명해졌습니다. SDK 의 USB 통신 파일 설명에도 제조사 프린터 드라이버가 아니라 Windows 기본 USB 인쇄 드라이버(usbprint.sys) 위에서 도는 것으로 적혀 있었습니다. 지금 키오스크처럼 장치만 잡혀 있는 상태에서 쓰는 방식이었습니다.

### 드라이버가 없으면 SDK 로 USB 에 바로 보내게 했다

- **길 고르기:** 그 이름의 Windows 프린터가 신포니아 드라이버로 있으면 예전처럼 드라이버로, 없으면 SDK 로 USB 에 바로 보내게 했습니다. 어느 길로 갔는지와 이유는 기록에 남겼습니다.
- **순서:** 출력에 성공한 예제와 같은 순서를 따랐습니다. 프린터 찾기 → 열기 → 상태 읽기 → 4x6 작업 만들기 → 보내기 → 끝날 때까지 확인 → 닫기. USB 는 작업마다 열고 닫아 다른 프로그램과 같이 잡지 않게 했습니다.
- **2컷 자르기:** 걸린 용지가 반으로 자르기를 지원한다고 알려 줄 때만 자르고, 아니면 자르지 않은 4x6 한 장으로 내보내며 이유를 기록하게 했습니다.
- **오류:** 덮개 열림, 리본 없음, USB 빠짐, 다른 프로그램이 USB 를 쓰는 중이면 그 원인과 오류 코드를 화면에 그대로 보이게 했습니다.
- **설치본:** 필요한 SDK 파일이 하나라도 빠지면 설치본 빌드가 실패하게 검사를 붙였습니다.

### 고치다 찾은 더 위험한 동작

화면 앱에는 설정한 프린터 이름이 Windows 에 없으면 그 이름을 Windows 기본 프린터로 바꿔 넘기는 대비책이 있었습니다. 이름이 조금 달라도 일단 인쇄되게 하려고 둔 것이었습니다.

드라이버가 없는 이 키오스크에서는 그 대비책이 손님 사진을 기본 프린터로 보낼 수 있었습니다. 기본 프린터가 PDF 로 저장하는 가상 프린터라면, 손님은 돈을 냈는데 종이는 나오지 않고 오류도 뜨지 않았을 것입니다. 그래서 이 프린터는 기본 프린터로 바꾸지 않고 설정한 이름 그대로 장치 프로그램에 넘겨, 장치 프로그램이 SDK 길을 고르게 했습니다.

### 아직 남은 확인

예제 프로그램은 32비트로 돌았고, 우리 장치 프로그램은 64비트입니다. 64비트 프로그램은 32비트 DLL 을 불러오지 못하니 SDK 의 64비트 파일을 넣었습니다. 이 64비트 길로 실제 출력과 2컷 자르기가 되는지는 새 판을 그 키오스크에 올린 뒤 확인할 일로 남았습니다.

## 코드로 보기 (개념 재현)

이름은 모두 설명용 더미입니다.

키오스크 PC 에서는 이렇게 "장치"와 "프린터"를 따로 봤습니다. 읽기만 하는 명령입니다.

```powershell
# 1. Windows 프린터(인쇄 대기열) 목록 - 여기에 없으면 드라이버로는 인쇄할 수 없다
Get-Printer | Select-Object Name, DriverName, PortName

# 2. 설치된 프린터 드라이버 - 제조사 드라이버가 있는지
Get-PrinterDriver | Where-Object { $_.Name -match 'Sinfonia|CHC' }

# 3. 지금 연결된 USB 장치 - 장치로는 잡혀 있는지
Get-PnpDevice -PresentOnly | Where-Object { $_.FriendlyName -match 'Sinfonia|CHC' } |
  Select-Object Status, Class, FriendlyName
```

```text
1. Get-Printer       : (다른 포토 프린터, PDF, XPS, 팩스) - 신포니아 없음
2. Get-PrinterDriver : (없음)
3. Get-PnpDevice     : OK  ...  SINFONIA CHC-S2245     <- 장치는 있다
```

장치 프로그램이 길을 고르는 규칙과, 화면 앱의 이름 대비책을 고친 모습입니다.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

enum PrintRoute { DriverQueue, DirectUsb }

class InstalledQueue
{
    public string Name;
    public string Driver;
    public bool IsDefault;
}

static class PhotoPrinterRouter
{
    // 장치 프로그램: 제조사 드라이버 대기열이 있으면 예전 길, 없으면 SDK 로 USB 에 바로
    public static (PrintRoute route, string why) RouteFor(string name, IEnumerable<InstalledQueue> queues)
    {
        var queue = queues.FirstOrDefault(q => q.Name == name);
        if (queue == null)
            return (PrintRoute.DirectUsb, $"'{name}' 대기열이 없음 - SDK 로 USB 에 보냄");
        if (!queue.Driver.Contains("Sinfonia"))
            return (PrintRoute.DirectUsb, $"'{name}' 대기열의 드라이버가 제조사 것이 아님({queue.Driver}) - SDK 로 보냄");
        return (PrintRoute.DriverQueue, $"'{name}' 대기열이 있음 - 드라이버로 보냄");
    }

    // 화면 앱의 이름 대비책 - 고치기 전: 이름이 없으면 기본 프린터로 바꿔 넘겼다
    public static string QueueNameBefore(string wanted, List<InstalledQueue> queues)
    {
        if (queues.Any(q => q.Name == wanted)) return wanted;
        var fallback = queues.FirstOrDefault(q => q.IsDefault);
        return fallback != null ? fallback.Name : wanted;     // PDF 가상 프린터가 기본이면 그리로 간다
    }

    // 고친 뒤: USB 로 바로 인쇄할 수 있는 프린터는 이름을 그대로 넘긴다
    public static string QueueNameAfter(string wanted, List<InstalledQueue> queues, bool canPrintOverUsb)
    {
        if (queues.Any(q => q.Name == wanted)) return wanted;
        if (canPrintOverUsb) return wanted;                    // 장치 프로그램이 SDK 길을 고른다
        var fallback = queues.FirstOrDefault(q => q.IsDefault);
        return fallback != null ? fallback.Name : wanted;
    }
}
```

```csharp
var queues = new List<InstalledQueue> {
    new InstalledQueue { Name = "Other Photo Printer", Driver = "Other Driver" },
    new InstalledQueue { Name = "PDF Printer", Driver = "PDF Driver", IsDefault = true },
};

PhotoPrinterRouter.QueueNameBefore("Sinfonia CHC-S2245", queues);        // "PDF Printer"  - 사진이 PDF 로 갈 뻔했다
PhotoPrinterRouter.QueueNameAfter("Sinfonia CHC-S2245", queues, true);   // "Sinfonia CHC-S2245"
PhotoPrinterRouter.RouteFor("Sinfonia CHC-S2245", queues);               // (DirectUsb, "'Sinfonia CHC-S2245' 대기열이 없음 - SDK 로 USB 에 보냄")
```

## 💡 배운 것

- **"장치가 연결돼 있다"와 "Windows 가 그 장치로 인쇄할 수 있다"는 다른 층이었습니다.** USB 장치 목록에는 있어도 프린터(대기열) 목록에 없으면 드라이버로 인쇄하는 프로그램은 보낼 곳이 없었습니다. 둘을 따로 봐야 한다는 걸 배웠습니다.
- **우리 코드를 고치기 전에 제조사 예제로 하드웨어부터 갈랐습니다.** 예제가 출력되는 걸 보고 나니 원인이 "우리 쪽에 길이 없다"로 좁혀졌고, 따라갈 순서도 그 예제에서 얻었습니다.
- **조용한 대비책은 오류를 숨기고 엉뚱한 곳으로 보냈습니다.** "없으면 기본 프린터로"는 편해 보였지만, 이 경우에는 손님 사진을 PDF 로 보낼 수 있었습니다. 정확한 사유로 실패하는 편이 낫다는 걸 배웠습니다.
- **64비트 프로그램에는 64비트 DLL 이 필요했습니다.** 예제가 32비트로 출력됐다고 해서 우리 64비트 프로그램이 같은 파일로 되는 게 아니었습니다. [2026-10-28 글](../새기술/2026-10-28-64비트-프로그램은-32비트-DLL-을-불러오지-못해서-도우미-프로그램이-있었다.md)에서 배운 것을 다시 배웠습니다.

## 소감

처음 질문은 "어느 DLL 이 최신인가"였는데, 답은 "지금은 그 DLL 을 아무도 부르지 않는다"였습니다. 질문을 그대로 풀기 전에 지금 실제로 어떤 길로 인쇄하는지부터 따라가 본 게 시간을 가장 많이 아꼈습니다. 원격 기계에 직접 들어갈 수 없어서 읽기만 하는 점검 명령을 만들어 부탁했는데, 한 번에 필요한 걸 다 모으게 짠 덕분에 오가는 횟수도 줄었습니다. 실제 출력 확인이 남아 있으니, 새 판이 올라가면 그 결과로 이 글을 마무리하려고 합니다.
