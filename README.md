# 🌉 FriendsBridge

친구, 연인과 함께한 추억을 날짜별로 기록하는 다이어리 앱입니다.
Kotlin으로 만든 Android 앱이고, 회원 관리와 데이터 저장은 Firebase를 사용했습니다.

<p align="center">
<img src="https://user-images.githubusercontent.com/87933620/169989272-ebfe8741-87ac-415f-8872-093c97576057.gif" width="260"/> <img src="https://user-images.githubusercontent.com/87933620/169989566-22602648-8cbe-4d64-896c-8ee24bdad77d.gif" width="260"/>
</p>

| 항목 | 내용 |
| --- | --- |
| 기간 | 2022.02 |
| 형태 | Guru2 Android 해커톤, 4인 팀 (20조) |
| 내 역할 | 기획·UI 디자인, 로그인·회원가입, 메모 작성·목록 |

### 내가 맡은 부분

- **기획·UI 디자인**: 와이어프레임과 화면 구성, 앱 분위기에 맞춘 색상·아이콘·글꼴 선정
- **로그인·회원가입**: Firebase Authentication으로 이메일/비밀번호 가입과 Google 로그인 구현. 가입 시 이메일·비밀번호 형식을 검사하고, 프로필 사진은 Cloud Storage에 `uid` 이름으로 저장
- **메모 작성·목록**: 날짜 선택 다이얼로그로 기록을 작성해 Realtime Database에 저장하고, 목록 화면은 데이터 변경을 구독해 바로 갱신

> 개발 과정의 커밋과 PR 기록은 팀 원본 저장소 [1ny0ung/FriendsBridgeApp](https://github.com/1ny0ung/FriendsBridgeApp)에 있습니다(제 커밋 33개, PR 6개). 이 저장소는 최종 소스와 발표 자료를 정리해 둔 곳입니다.

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| Language | Kotlin |
| Android | Activity / Fragment, ListView + Adapter, AlertDialog, DatePickerDialog (minSdk 24, targetSdk 29) |
| Backend (BaaS) | Firebase Authentication (이메일, Google 로그인), Realtime Database, Cloud Storage |

## 주요 기능

| 화면 | 기능 |
| --- | --- |
| 스플래시 | 다리를 건너는 기차 애니메이션 후 로그인 화면으로 이동 |
| 회원가입 | 프로필 사진(갤러리 선택), 닉네임, 이메일, 비밀번호 입력. 이메일 형식과 비밀번호 규칙(영문·숫자·특수문자 포함 8~20자)을 정규식으로 검사 |
| 로그인 | 이메일/비밀번호 로그인, Google 계정 로그인. 구글로 처음 들어온 사용자는 DB에 회원 정보를 추가 |
| 메모 작성 | 날짜를 고르고 그날의 기록을 작성해 저장 |
| 메모 목록 | 내가 쓴 기록을 목록으로 보여주고, 새 글이 저장되면 바로 반영 |
| 마이페이지 | 닉네임, 계정, 프로필 사진 확인, 로그아웃 |

## 데이터 구조

```
Realtime Database
├── users/{uid}/      닉네임, 이메일, uid, 프로필 사진 경로
└── myMemo/{uid}/     날짜, 메모 내용 (push로 누적 저장)

Cloud Storage
└── userProfileImgs/{uid}   프로필 사진
```

- 사용자마다 `uid` 아래에 데이터를 두어 로그인한 사람의 기록만 읽고 쓰도록 했습니다.
- 목록 화면은 `addValueEventListener`로 경로를 구독해서 데이터가 바뀌면 자동으로 다시 그립니다.

## 발표 자료

전체 발표 자료와 시연 영상은 [Google Drive](https://drive.google.com/drive/folders/1sp6DmWyv4PMj63gCP1X__MamCfw6TG8k?usp=sharing)에도 있습니다.

<details>
<summary>슬라이드 펼쳐 보기 (15장)</summary>

![1](pdfimg/0001.jpg)
![2](pdfimg/0002.jpg)
![3](pdfimg/0003.jpg)
![4](pdfimg/0004.jpg)
![5](pdfimg/0005.jpg)
![6](pdfimg/0006.jpg)
![7](pdfimg/0007.jpg)
![8](pdfimg/0008.jpg)
![9](pdfimg/0009.jpg)
![10](pdfimg/0010.jpg)
![11](pdfimg/0011.jpg)
![12](pdfimg/0012.jpg)
![13](pdfimg/0013.jpg)
![14](pdfimg/0014.jpg)
![15](pdfimg/0015.jpg)

</details>

## 실행 방법

1. Android Studio에서 프로젝트를 엽니다.
2. Firebase 콘솔에서 Android 앱을 등록하고 받은 `google-services.json`을 `app/` 폴더에 넣습니다.
3. Authentication에서 이메일/비밀번호와 Google 로그인을 켜고, Realtime Database와 Storage를 만듭니다.
4. 에뮬레이터나 기기에서 실행합니다.

## 남은 과제

- 기획 단계에서 정한 기본 질문 기능, 그룹 링크 생성·초대, 그룹 문화생활 추천 기능은 해커톤 이후 발전 과제로 남겨 두었습니다.
