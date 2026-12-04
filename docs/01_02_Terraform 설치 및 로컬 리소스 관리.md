<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/32d48488-f327-401c-9cec-9a7ea94e4d55" />

# Terraform 프로젝트식 학습

## 1장 2교시 - Terraform 설치 및 로컬 리소스 관리

### 1. 실습 환경

| 항목 | 구성 |
|---|---|
| 가상화 | VMware Workstation |
| OS | Ubuntu Server 24.04 |
| 서버 | terraform01 |
| 코드 편집기 | VS Code + Remote SSH |
| Provider | HashiCorp Local Provider |
| 실습 목적 | 리소스 생성·변경·삭제 및 상태 관리 |

### 2. Local Provider란?

Terraform에서 로컬 파일 등의 리소스를 관리하기 위한 플러그인이다.

이번 실습에서는 AWS 대신 Local Provider를 사용하여 Terraform의 기본 동작 원리를 학습한다.

### 3. main.tf 코드

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.0"
    }
  }
}

resource "local_file" "marble" {
  filename = "${path.module}/marble.txt"
  content  = "Marble Terraform Version 2!"
}

output "file_path" {
  value = local_file.marble.filename
}
```

#### 코드 구성

| 블록 | 역할 |
|---|---|
| terraform | 사용할 Provider 및 Terraform 설정 정의 |
| resource | 생성하고 관리할 리소스 정의 |
| output | 리소스의 정보를 출력 |

#### 주요 속성

| 속성 | 의미 |
|---|---|
| required_providers | 필요한 Provider 선언 |
| source | Provider 다운로드 대상 |
| version | Provider 버전 범위 |
| local_file | 로컬 파일 리소스 유형 |
| marble | Terraform 내부 리소스 이름 |
| filename | 생성할 파일 경로 |
| path.module | 현재 모듈의 디렉터리 경로 |
| content | 파일에 저장할 내용 |
| value | 출력할 값 |

#### 리소스 참조 방식

`local_file.marble.filename`

- local_file : 리소스 유형
- marble : 리소스 이름
- filename : 참조할 속성

**참조 구조:** `리소스 유형.리소스 이름.속성`

### 4. Terraform 핵심 명령어

| 명령어 | 역할 |
|---|---|
| terraform version | 설치 버전 확인 |
| terraform init | Provider 다운로드 및 초기화 |
| terraform fmt | 코드 형식 정리 |
| terraform validate | 코드 문법 및 구조 검사 |
| terraform plan | 변경 계획 확인 |
| terraform apply | 리소스 생성 및 변경 |
| terraform output | 출력값 확인 |
| terraform state list | 관리 리소스 목록 확인 |
| terraform state show | 리소스 상세 상태 확인 |
| terraform destroy | 관리 리소스 삭제 |

### 5. Terraform 실습 순서

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

리소스 생성 결과 확인

```bash
cat marble.txt
terraform output
terraform state list
terraform state show local_file.marble
```

리소스 삭제 및 검증

```bash
terraform plan -destroy
terraform destroy
terraform state list
```

### 6. 터미널 출력 결과 해석

| 출력 메시지 | 의미 |
|---|---|
| Initializing the backend | State 관리 환경 초기화 |
| Initializing provider plugins | Provider 초기화 |
| Installing provider | Provider 설치 |
| Successfully initialized | 초기화 성공 |
| The configuration is valid | 코드 검증 성공 |
| Creating | 리소스 생성 중 |
| Creation complete | 리소스 생성 완료 |
| Apply complete | 변경 적용 완료 |
| Must be replaced | 리소스 교체 필요 |
| Forces replacement | 속성 변경으로 교체 필요 |
| Known after apply | 적용 후 값 결정 |
| No changes | 변경할 리소스 없음 |
| Destroying | 리소스 삭제 중 |
| Destroy complete | 삭제 완료 |

#### Plan 결과 해석

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

- add : 생성할 리소스 수
- change : 수정할 리소스 수
- destroy : 삭제할 리소스 수

| 기호 | 의미 |
|---|---|
| + | 리소스 생성 |
| ~ | 기존 리소스 수정 |
| - | 리소스 삭제 |
| -/+ | 기존 리소스 삭제 후 재생성 |

### 7. Terraform State

State는 Terraform이 관리하는 리소스의 상태와 실제 리소스의 연결 정보를 기록하는 데이터이다.

| 파일 및 디렉터리 | 역할 |
|---|---|
| main.tf | 원하는 리소스 상태 정의 |
| marble.txt | 실제 생성된 리소스 |
| .terraform/ | Provider 등 작업 데이터 |
| .terraform.lock.hcl | Provider 버전 및 체크섬 기록 |
| terraform.tfstate | 리소스 관리 상태 정보 |
| terraform.tfstate.backup | 이전 State 백업 |

State에는 민감정보가 포함될 수 있으므로 GitHub에 공개하지 않는다.

### 8. Drift 및 장애 복구

Drift란 Terraform 외부에서 리소스가 변경되어
코드에 정의된 상태와 실제 상태가 달라지는 현상이다.

#### 장애 재현

```bash
rm marble.txt
terraform plan
```

#### 장애 복구

```bash
terraform apply
cat marble.txt
```

#### 동작 원리

정상 리소스
    ↓
파일 수동 삭제 (Drift 발생)
    ↓
terraform plan (상태 차이 감지)
    ↓
terraform apply (리소스 재생성)
    ↓
정상 상태 복구

Terraform은 상시 감시 도구가 아니므로 자동으로 즉시 복구하지 않는다.

### 9. 주요 오류 및 장애 대응

| 오류 | 점검 사항 |
|---|---|
| Command not found | Terraform 설치 및 PATH 확인 |
| Failed to install provider | 인터넷 및 DNS 연결 확인 |
| Permission denied | 파일 및 디렉터리 권한 확인 |
| Missing required argument | 필수 속성 누락 확인 |
| Invalid block definition | HCL 문법 확인 |
| No configuration files | 작업 디렉터리 및 .tf 파일 확인 |

### 10. 핵심 요약

- terraform : 어떤 도구를 사용할 것인가?
- resource : 무엇을 만들 것인가?
- output : 어떤 결과를 보여줄 것인가?
- State : 어떤 리소스를 관리하고 있는가?
- Drift : 코드와 실제 리소스 상태의 불일치

**Terraform 기본 작업 흐름**

코드 작성 → init → validate → plan → apply → 검증 → destroy

**실습 핵심:** Terraform은 원하는 상태와 실제 상태를 비교하여 필요한 리소스를 생성·변경·삭제한다.
