<div align="center">

# ⏰ Time Off Request Web App

### 🚀 20인 미만 소규모 조직을 위한 간편한 휴가 관리 솔루션

[![Google Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://script.google.com/)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)](https://sheets.google.com/)
[![MIT License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](../blob/main/LICENSE)

[📖 빠른 시작](#-빠른-시작) • 
[💾 설치하기](./설치-가이드) • 
[📚 문서](./문서-목차) • 
[❓ FAQ](./FAQ)

</div>

---

## ✨ 주요 기능

| 기능 | 설명 |
|------|------|
| 📝 **간편한 신청** | 웹 폼으로 클릭 몇 번이면 휴가 신청 완료 |
| 📊 **자동 기록** | Google Sheets에 자동으로 데이터 저장 |
| 📧 **이메일 알림** | 신청/승인 시 자동 이메일 발송 |
| 👥 **승인 관리** | 관리자가 쉽게 승인/반려 처리 |
| 📱 **모바일 지원** | 모바일 브라우저에서도 원활한 사용 |
| 🔒 **보안** | Google Workspace 인증 기반 |

---

## 🚀 빠른 시작

### 1️⃣ 사용자 (휴가 신청)
```
웹 앱 URL 접속 → 정보 입력 → 제출 → 완료!
```
👉 자세한 사용법: [휴가 신청 방법](./휴가-신청-방법)

### 2️⃣ 관리자 (최초 설치)
```
Google Sheets 생성 → Apps Script 연결 → 폼 설정 → 배포
```
👉 자세한 설치법: [설치 가이드](./설치-가이드)

---

## 📚 문서 목차

### 👤 사용자 가이드
- 📝 [휴가 신청 방법](./휴가-신청-방법)
- 📊 [휴가 현황 확인](./휴가-현황-확인)
- 🔔 [알림 설정](./알림-설정)

### 👨‍💼 관리자 가이드
- 💾 [설치 가이드](./설치-가이드) - **시작은 여기서!**
- ⚙️ [초기 설정](./초기-설정)
- ✅ [승인 프로세스](./승인-프로세스)
- 🎨 [폼 커스터마이징](./폼-커스터마이징)
- 📧 [이메일 알림 설정](./이메일-알림-설정)

### 👨‍💻 개발자 가이드
- 🛠️ [개발 환경 설정](./개발-환경-설정)
- 📁 [코드 구조](./코드-구조)
- 🚀 [배포 가이드](./배포-가이드)
- 🔌 [API 연동](./API-연동)

### 🆘 문제 해결
- ❓ [자주 묻는 질문 (FAQ)](./FAQ)
- 🐛 [문제 해결](./문제-해결)
- 💬 [이슈 등록하기](../issues)

---

## 🎯 이런 분들께 추천합니다

<table>
<tr>
<td align="center" width="33%">
<h3>🏢 스타트업</h3>
복잡한 HR 시스템 없이<br/>
간단하게 휴가 관리
</td>
<td align="center" width="33%">
<h3>👥 소규모 팀</h3>
20인 미만 조직에<br/>
최적화된 솔루션
</td>
<td align="center" width="33%">
<h3>💰 예산 절감</h3>
무료 Google Workspace로<br/>
비용 걱정 없이 사용
</td>
</tr>
</table>

---

## 🎬 데모 영상

> 📹 곧 추가 예정입니다!

---

## 📊 시스템 구조
```
┌─────────────┐      ┌──────────────────┐      ┌─────────────┐
│   사용자    │ ───> │  웹 앱 (Form)    │ ───> │ Google      │
│  (Browser)  │      │ Google Apps      │      │ Sheets      │
│             │ <─── │ Script           │ <─── │ (Database)  │
└─────────────┘      └──────────────────┘      └─────────────┘
                              │
                              ▼
                     ┌─────────────────┐
                     │  Gmail (알림)    │
                     └─────────────────┘
```

---

## 💡 왜 이 프로젝트를 만들었나요?

> "작은 회사에서 간단히 휴가 관리를 하고 싶은데, 
> 복잡한 HR 시스템은 부담스럽고 엑셀 수기 작성은 비효율적이었습니다.
> Google Apps Script로 누구나 쉽게 사용하고 개발할 수 있어 효율적입니다."

---





