# CareEyes

YOLO11 기반 공항 활주로 이상물체 탐지 및 알림 웹 서비스
공항 CCTV 영상을 AI로 분석해 **활주로 내 이상물체를 탐지**하고, **탐지 내역 관리**, **처리 상태 변경**, **현장 작업자 문자 알림** 기능을 제공하는 서비스입니다.

---

## ✨ 주요 기능

* **회원가입 / 로그인 / 카카오 로그인**

  * 일반 로그인 및 세션 기반 사용자 인증
  * 기존 회원 계정과 카카오 계정 연동 및 해제
  * 관리자 / 작업자 권한 구분
    
* **이상물체 탐지**

  * YOLO11을 활용한 사람, 차량, 조류, 포유류 탐지
  * 탐지 이미지와 객체 종류·수량 저장
  * CCTV별 탐지 내역 제공
    
* **탐지 내역 관리**
  
  * 탐지 이미지, 위치, 시간, 객체 정보 조회
  * 미처리 / 처리 중 / 처리 완료 상태 관리
    
* **작업자 알림**

  * 탐지 객체 종류와 수량을 문자 내용으로 가공
  * 알림이 활성화된 작업자에게 Solapi 문자 일괄 발송
  * 작업자별 알림 일시정지 및 재개
  * 일시정지 시간 종료 후 알림 상태 자동 복구
    
* **관리자 대시보드**

  * CCTV 및 활주로 운영 현황 조회
  * 작업자 목록과 알림 상태 확인
  * 객체 유형별·기간별 탐지 데이터 확인

---

## 🧩 서비스 컨셉 / 차별점

* 관리자가 여러 CCTV 화면을 계속 확인하는 방식에서 벗어나, **AI가 이상물체를 탐지하고 알림까지 전달**합니다.
* 탐지 결과를 단순히 보여주는 데 그치지 않고, **탐지 이력과 처리 상태를 함께 관리**할 수 있습니다.
* 작업자별로 알림 수신 여부와 일시정지 시간을 설정하여 **현장 상황에 맞는 알림 관리**가 가능합니다.
* AI 탐지부터 관리자 확인, 작업자 문자 알림까지 하나의 흐름으로 연결했습니다.

---

## 🏗️ 시스템 구성

* Frontend: React (Vite) + TypeScript
* Backend: Spring Boot + MyBatis
* AI Server: Flask + YOLO11
* DB: MySQL
* Infrastructure: Nginx, Docker, Naver Cloud Platform

흐름:

1. AI Server가 CCTV 영상을 분석
2. 이상물체 탐지 시 객체 종류·수량 및 CCTV 정보를 Backend에 전달
3. 저장된 탐지 결과를 관리자 화면에 제공
4. Backend가 알림이 활성화된 작업자를 조회
5. 탐지 정보를 문자 메시지로 가공해 작업자에게 일괄 발송
6. 관리자가 탐지 건의 처리 상태를 변경

---

## 🛠️ Tech Stack

* **Frontend**: React, TypeScript, Vite, Axios, Chart.js
* **Backend**: Java 17, Spring Boot, MyBatis, Spring Scheduler
* **AI**: Python, Flask, Ultralytics YOLO11, PyTorch, OpenCV
* **Database**: MySQL
* **External API**: Kakao API, Solapi
* **Infrastructure**: Nginx, Docker, Ubuntu, Naver Cloud Platform

---

## 👩‍💻 담당 역할

### 회원 및 인증

* 회원가입, 중복 확인, 로그인·로그아웃 API 구현
* 세션 기반 로그인 사용자 정보 관리
* 카카오 로그인 및 기존 회원 계정 연동·해제 구현

### 탐지 이벤트

* AI Server의 이상물체 탐지 정보 수신
* 탐지 내역·CCTV 목록 조회 및 처리 상태 변경 API 구현

### 작업자 알림

* 탐지 객체 종류와 수량을 문자 메시지 형식으로 가공
* Solapi SDK를 활용한 작업자 대상 문자 일괄 발송
* 작업자별 알림 일시정지·비활성화·재개 기능 구현
* Spring Scheduler를 활용한 알림 상태 자동 복구

### Database

* 회원·CCTV·탐지 이벤트·탐지 객체 관련 DB 및 MyBatis Mapper 구성

---

## 🗃️ DB 구조 (요약)

- **MEMBERS**: 회원·권한·카카오 연동·알림 상태 관리
- **CCTV**: CCTV 위치와 탐지 활성화 상태 관리
- **DETECT_EVENT**: 이상물체 탐지 이력과 처리 상태 관리
- **DETECT_ITEM**: 탐지 객체 유형과 수량 관리

---

## 🔔 알림 처리 흐름

* AI Server에서 전달받은 탐지 객체 정보를 종류별로 집계합니다.
* 알림이 활성화된 작업자의 전화번호를 조회합니다.
* CCTV 위치, 탐지 시간, 객체 종류와 수량을 문자 내용으로 구성합니다.
* Solapi SDK를 통해 대상 작업자에게 문자를 일괄 발송합니다.
* 작업자가 알림을 일시정지하면 만료 시간을 저장하고, Scheduler가 주기적으로 확인해 알림 상태를 다시 활성화합니다.

---

> 실행 전 MySQL 연결 정보와 Kakao API, Solapi 관련 환경설정이 필요합니다.

### 1) Frontend

```bash
cd frontend
npm install
npm run dev
```

### 2) Backend

```bash
cd backend
./mvnw spring-boot:run
```

### 3) AI Server

```bash
cd ai-server
pip install -r requirements.txt
python main.py
```
