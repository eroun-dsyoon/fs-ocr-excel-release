# 재무제표 OCR 엑셀 변환기 (Windows)

스캔한 재무상태표·손익계산서(이미지 PDF, JPG, PNG)를 엑셀(.xlsx) 파일로 변환합니다.
변환은 사용자 PC 안에서만 실행됩니다. 파일을 외부 서버로 전송하지 않습니다.

<p align="center">
  <a href="https://github.com/eroun-dsyoon/fs-ocr-excel-release/releases/download/v1.0.1/FsOcrExcel-Setup-1.0.1.exe">
    <img src="https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/download-button.png" width="640" alt="Windows용 설치 파일 다운로드">
  </a>
</p>

<p align="center">
  <a href="https://github.com/eroun-dsyoon/fs-ocr-excel-release/releases/download/v1.0.1/fs-ocr-samples-large-companies.zip"><img src="https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/button-samples-large.png" width="400" alt="시험용 스캔 PDF 대기업 10종"></a>
  <a href="https://github.com/eroun-dsyoon/fs-ocr-excel-release/releases/download/v1.0.1/fs-ocr-samples-startups.zip"><img src="https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/button-samples-startup.png" width="400" alt="시험용 스캔 PDF 스타트업 11종"></a>
</p>

- **설치 중 "Windows의 PC 보호" 창이 표시되면 [추가 정보] → [실행]을 클릭합니다.** 자세한 방법은 아래 1. 설치를 참고하십시오.
- 요구 사항: Windows 10·11 (64비트). 설치 파일 크기는 약 84MB입니다. 관리자 권한은 필요하지 않습니다.
- 시험용 PDF가 없으면 위의 시험용 스캔 PDF 묶음(ZIP)을 내려받아 사용하십시오. 압축을 해제한 뒤 PDF 파일을 등록합니다.

---

## 1. 설치

1. 위의 녹색 **Windows용 설치 파일 다운로드** 버튼을 클릭합니다.
2. 내려받은 `FsOcrExcel-Setup-1.0.1.exe`를 실행합니다.
   Edge 브라우저가 "일반적으로 다운로드되지 않습니다"라고 표시하면 파일 옆 **…** 메뉴에서 **유지**를 클릭하고, 이어서 **그래도 계속**을 클릭합니다.
3. 파란색 **"Windows의 PC 보호"** 창이 표시되면 아래 4~5단계를 따릅니다. 창이 표시되지 않으면 6단계로 이동합니다.
4. 창 안의 **추가 정보** 글자(밑줄 링크)를 클릭합니다. 이 창에는 처음에 "실행 안 함" 버튼만 표시됩니다.

   ![① 추가 정보 클릭](https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/smartscreen_1.png)

5. 새로 표시된 **실행** 버튼을 클릭합니다. **실행 안 함**을 클릭하면 설치가 중단됩니다.

   ![② 실행 클릭](https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/smartscreen_2.png)

   > 이 경고는 Microsoft Defender SmartScreen이 코드 서명 인증서가 없는 프로그램에 표시합니다. 위 그림은 안내용 예시이며, 실제 창의 모양은 Windows 버전에 따라 조금 다릅니다.

6. 설치 마법사에서 **다음**을 클릭하고, 마지막 화면에서 **마침**을 클릭합니다.
7. 바탕 화면 또는 시작 메뉴의 **재무제표 OCR 엑셀 변환기**를 실행합니다.

## 2. 사용 방법

### ① 파일 추가

**파일 추가** 버튼을 선택합니다. PDF·이미지 파일을 여러 개 한 번에 선택할 수 있습니다.
파일을 창 안으로 끌어 놓아도 등록됩니다.

![① 파일 추가](https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/app_01_start.png)

### ② 목록 확인 → ③ 저장 위치 선택 → ④ 변환 시작

- ② 등록한 파일이 목록에 표시됩니다. 잘못 등록한 파일은 선택한 뒤 **선택 항목 삭제**를 선택합니다.
- ③ 엑셀 저장 위치를 선택합니다. 기본값은 **원본 파일과 같은 폴더**입니다. 다른 폴더에 저장하려면 **지정 폴더**와 **폴더 선택**을 사용합니다.
- ④ **엑셀로 변환** 버튼을 선택합니다.

![② 목록 ③ 저장 위치 ④ 변환](https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/app_02_files.png)

### ⑤ 진행 상황 확인

진행 막대와 각 파일의 상태 열에 처리 중인 페이지가 표시됩니다. 한 페이지에 약 2~7초가 걸립니다. 처리 시간은 PC 성능에 따라 다릅니다.

![⑤ 진행 상황](https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/app_03_running.png)

### ⑥ 결과 열기

변환이 끝나면 상태 열에 "완료 · 페이지 수 · 검산 결과"가 표시됩니다.
**결과 폴더 열기**를 선택하면 엑셀 파일이 있는 폴더가 열립니다. 목록의 파일을 두 번 선택하면 해당 엑셀 파일이 바로 열립니다.

![⑥ 결과 폴더 열기](https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/app_04_done.png)

## 3. 결과 엑셀 확인 방법

엑셀 파일의 첫 시트는 **검산** 시트입니다. 두 번째 시트부터 원본 페이지마다 시트 하나가 만들어집니다.

### 검산 시트

프로그램이 회계 항등식과 소계를 자동으로 계산해 표기값과 비교합니다.
예: 유동자산 = 하위 과목의 합, 자산총계 = 부채총계 + 자본총계.
**불일치** 행이 있으면 해당 셀(마지막 열에 표시)을 원본과 대조하십시오.

![검산 시트](https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/excel_check.png)

위 예시는 팩스 품질 시료입니다. 원본의 재고자산 `5,086,542,264`를 OCR(광학 문자 인식)이 `4,986,542,264`로 읽었습니다. 검산이 1억 원 차이를 찾아 **불일치**로 표시했습니다.

### 재무제표 시트

과목은 A열, 금액은 B열부터 들어갑니다. 금액은 숫자 형식이므로 바로 계산에 사용할 수 있습니다. 괄호·△ 표기는 음수로 변환됩니다.

![재무제표 시트](https://raw.githubusercontent.com/eroun-dsyoon/fs-ocr-excel-release/main/docs/images/excel_sheet.png)

셀 색상의 의미는 다음과 같습니다. 색칠된 셀만 원본과 대조하면 됩니다.

| 색상 | 의미 | 조치 |
|---|---|---|
| 빨강 | 검산 불일치 | 반드시 원본과 대조하고 수정합니다. |
| 주황 | 숫자 형식 이상(예: 쉼표를 마침표로 읽음) | 값은 자동 보정되어 있습니다. 원본과 대조합니다. |
| 노랑 | OCR 신뢰도 낮음 | 과목명·금액을 원본과 대조합니다. |

## 4. 인식 정확도 (1.0.1 시험 결과)

DART(금융감독원 전자공시) 공시 원문의 재무제표를 스캔 이미지로 만들어 정답과 셀 단위로 비교했습니다.

| 시료 | 스캔 조건 | 페이지 | 금액 일치율 |
|---|---|---|---|
| 대기업 연결재무제표 10종 | 200dpi | 30 | 99.7% (1,465/1,470) |
| 스타트업 감사보고서 재무제표 11종 | 100~200dpi, 기울기, 팩스 | 53 | 99.8% (2,008/2,012) |

해상도별 금액 일치율(대기업 10종을 다시 스캔):

| 해상도 | 금액 일치율 | 과목명 일치율 |
|---|---|---|
| 200dpi | 99.7% | 97.8% |
| 150dpi | 99.5% | 97.7% |
| 100dpi | 98.8% | 89.1% |
| 75dpi | 92.7% | 53.3% |

- 150dpi 이상으로 스캔하십시오. 100dpi 이하에서는 과목명 오류가 늘어납니다.
- 검산이 불일치를 찾지 못하는 오류도 있습니다. 중요한 수치는 원본과 대조하십시오.

## 5. 파일 무결성 확인

`FsOcrExcel-Setup-1.0.1.exe` SHA-256: `fae9487c680d9043533207db179bd155ae24ac120cd9716c5172bdec94f607f2`

## 6. 문의

eRoun&Company Co., Ltd. (이로운앤컴퍼니)
