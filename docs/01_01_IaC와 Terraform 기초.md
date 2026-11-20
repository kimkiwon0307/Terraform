<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/101843f3-616d-4cb3-88c8-22a43f9b38ad" />

# Terraform 프로젝트식 학습

## 1장 1교시 - IaC와 Terraform 기초

### 1. IaC(Infrastructure as Code)란?
인프라를 AWS 콘솔에서 수동으로 구축하는 대신 **코드로 정의하고 관리하는 방식**이다.

**IaC를 사용하는 이유**
- 반복적인 인프라 구축 자동화
- 수동 작업으로 인한 설정 누락 및 실수 감소
- 동일한 인프라의 재구축 및 재사용
- Git을 통한 인프라 변경 이력 관리

### 2. Terraform이란?
HashiCorp에서 개발한 **선언형 IaC 도구**이다.

- AWS, Azure, GCP 등 다양한 클라우드 지원
- HCL 언어로 인프라 구성 작성
- 현재 상태와 원하는 상태를 비교하여 변경 계획 수립

**선언형:** 작업 순서가 아닌 원하는 인프라의 최종 상태를 정의하는 방식

### 3. Terraform 동작 원리

사용자(HCL 코드 작성)
    ↓
Terraform Core (설정·State 분석)
    ↓
AWS Provider (AWS API 통신)
    ↓
AWS API
    ↓
인프라 생성·변경·삭제 (VPC, EC2 등)

### 4. Terraform 핵심 구성요소

| 구성요소 | 역할 |
|---|---|
| HCL | Terraform 설정 언어 |
| Terraform Core | 코드 분석 및 변경 계획·실행 |
| Provider | AWS 등 외부 서비스 API와 통신 |
| Resource | Terraform으로 관리할 인프라 리소스 |
| State | 관리 리소스의 상태 및 연결 정보 기록 |

### 5. Terraform 코드 예시

```hcl
resource "aws_vpc" "marble" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "marble-vpc"
  }
}
```

- `resource`: 리소스 정의
- `aws_vpc`: AWS VPC 리소스 유형
- `marble`: Terraform 내부 리소스 이름
- `cidr_block`: VPC IP 주소 범위
- `tags`: AWS 리소스 태그

### 6. Terraform 핵심 명령어

| 명령어 | 역할 |
|---|---|
| `terraform init` | 작업 환경 초기화 |
| `terraform plan` | 생성·변경·삭제 계획 확인 |
| `terraform apply` | 인프라 변경 사항 실제 적용 |
| `terraform destroy` | 관리 중인 인프라 삭제 |

**기본 흐름:** `init → plan → apply`

### 7. 다른 도구와 비교

| 도구 | 주요 역할 |
|---|---|
| AWS 콘솔 | GUI로 인프라 직접 관리 |
| Terraform | 코드로 인프라 구축·관리 |
| CloudFormation | AWS 전용 IaC |
| Ansible | 서버 설정 및 소프트웨어 구성 자동화 |

### 핵심 요약

1. **IaC** = 인프라를 코드로 관리하는 방식
2. **Terraform** = 선언형 IaC 도구
3. **Provider** = AWS API와 통신하는 플러그인
4. **Resource** = VPC, EC2 등 관리 대상
5. **State** = Terraform의 리소스 관리 상태 정보
6. **init → plan → apply** = 기본 실행 순서
