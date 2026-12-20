# Janggi (장기) · Google Play 신고서

> **정식 출시 후보** 인앱 구매 없음. 성인 또는 보호자가 계산 문제를 풀고 ‘Fairy 열기’를 누르면 외부 브라우저에서 자발적으로 후원할 수 있습니다. 디지털 혜택은 없습니다. [이용약관](https://feboriq.github.io/document/janggi/policy/terms/)

2026년 12월 20일에 서명한 제출 후보는 `com.feboriq.janggi` 1.0.0 (3)입니다. 제출 AAB의 SHA-256은 `18e18a4b81f6be6ec6ade0ef5620668fad2ba3ac6ae6f6419526cddcf7b5a6b4`입니다.

[상세 설문 답변 및 근거](declarations.md) · [한국어 방침](privacy-policy.ko.md)

**개인정보처리방침 URL**

https://feboriq.github.io/document/janggi/policy/

**이용약관 URL**

https://feboriq.github.io/document/janggi/policy/terms/

## 앱 콘텐츠

| 항목 | 정식 출시 후보의 신고 내용 |
| --- | --- |
| 개인정보처리방침 | 위 한국어·영어 공개 주소를 입력합니다. [영문 원문](privacy-policy.md)도 확인합니다. |
| 앱 액세스 | 모든 기능에 계정이나 유료 자격 없이 접근 가능. 닉네임은 로컬 표시 이름입니다. |
| 데이터 보안 | 앱 기록은 기기에서 처리합니다. 외부 후원 결과를 받지 않습니다. 사용자 데이터 수집과 공유가 없습니다. |
| 계정 생성 및 삭제 | 계정 생성 기능 없음. 계정 삭제 URL은 해당 없음. 전체 삭제는 Android 앱 정보에서 저장공간을 지우거나 앱을 제거합니다. |
| 광고 및 광고 ID | 광고 없음. 광고 ID 사용 안 함. |
| 금융 기능 | 제공하는 금융 기능 없음. |
| 건강 앱 | 건강·의료 기능 없음. |
| 정부 앱 · 뉴스 및 잡지 | 두 항목 모두 해당 없음. |
| 결제 및 상호작용 | 인앱 구매, 구독, 확률형 상품, 도박, 채팅, 공개 게시물, 위치 공유 없음. 외부 후원은 선택 사항입니다. |
| 대상 연령 및 콘텐츠 | 만 5세 이하, 6~8세, 9~12세, 13~15세, 16~17세, 만 18세 이상 선택. |

## 심사자 확인 경로

1. 첫 실행 시 닉네임으로 `Player`를 입력합니다. 로그인이나 인증 코드는 필요 없습니다.
2. 친선경기에서 상대 급수를 선택하고 대국을 시작합니다. 기물 배치를 확인하고 장기판에서 기물을 이동해 AI의 응수를 확인합니다. 초기 포진과 수순도 기기에 남습니다.
3. 급수경기는 기기 내 급수와 전적에 반영됩니다. 다른 사용자와 연결되지 않습니다.

## 데이터 보안 및 콘텐츠 등급

닉네임, 급수, 승무패, 경기 설정과 진행 상태는 앱 전용 캐시에 저장합니다. Android가 캐시를 비우면 기록이 사라질 수 있습니다. 소리 설정은 별도 환경설정에 남습니다. 대국에 로그인은 필요하지 않습니다.

IARC 설문 유형은 **게임**이며 대한민국 등급은 **전체이용가**입니다. 장기판에서 기물을 움직여 상대 기물을 잡고 궁을 압박합니다. 실제 인물의 상해, 유혈, 성적 묘사나 실제 금전 보상은 없습니다. 대상 연령은 만 5세 이하부터 성인까지입니다. 교사 추천 프로그램에는 신청하지 않습니다.

## 제출 직전 확인

- [ ] [판매자 상태](../../common/trader-status.md)를 확인합니다. 판매자 앱에는 [이용약관](https://feboriq.github.io/document/janggi/policy/terms/)의 주소를 등록합니다. 개인정보처리방침 주소와 구분합니다.
- [x] 장기 업로드 인증서와 위 후보의 서명 및 해시를 대조했습니다. 내부 테스트 코드 2는 이전 결제 모듈을 포함하므로 프로덕션에 사용하지 않습니다.
- [x] 정식 후보에는 결제 SDK와 인터넷 권한이 없습니다. 공개 또는 비공개 테스트를 추가하거나 데이터 전송 방식이 바뀌면 다시 확인합니다.
- [ ] 로그인·지역 제한 없이 열리는 읽기 전용 HTML 페이지를 앱 내부와 Play Console 양쪽에서 확인합니다. 지원 이메일은 kjuns1@naver.com입니다.
- [ ] 지정한 대상 연령과 실제 사용성을 대조하고 IARC 설문 결과와 콘솔의 추가 선언 요청을 확인합니다.

[앱 콘텐츠](https://support.google.com/googleplay/android-developer/answer/9859455?hl=ko) · [사용자 데이터](https://support.google.com/googleplay/android-developer/answer/10144311?hl=ko) · [데이터 보안](https://support.google.com/googleplay/android-developer/answer/10787469?hl=ko) · [금융](https://support.google.com/googleplay/android-developer/answer/13849271?hl=ko) · [건강](https://support.google.com/googleplay/android-developer/answer/14738291?hl=ko)
