# AWS
AWS 기능을 공부해보자


이 작업은 AWS 가입 후 프리티어를 활용했습니다.



ec2 생성

EC2 > 인스턴스 > 인스턴스 시작

<img width="1108" height="469" alt="6349b060-79d0-4ec0-8fbf-93dcf0145eea" src="https://github.com/user-attachments/assets/19b1eabf-7e87-4764-8a0b-3a49b3c21e2c" />


단순 테스트를 위함이라 Amazon Linux를 사용(스토리지 구성에서 유리함)

<img width="1098" height="240" alt="acad52a5-5ef1-4e4a-b52d-9117b81c8069" src="https://github.com/user-attachments/assets/9a212a48-7362-457b-b844-b566ea6f5ff5" />

프리 티어로 이용 가능한 인스턴스 선택

<img width="1109" height="183" alt="654e50cc-c476-43b4-b34b-a84e524296c7" src="https://github.com/user-attachments/assets/4caabcef-7d8a-451f-9763-f938b63015c5" />
<img width="595" height="532" alt="ae5c58f7-e3e2-45c8-a536-3f95f6e58bbc" src="https://github.com/user-attachments/assets/d8e5f446-5aea-47a4-bcc5-03f9d1af3536" />

키 생성 후 적용

<img width="1086" height="528" alt="e433e47f-4ca6-4395-bc24-409675a18ca6" src="https://github.com/user-attachments/assets/f3155079-5a5d-4032-9952-f222ea93c462" />

내 ip만 허용 후 패스. 테스트 용도가 아니면 http나 https 트래픽 설정도 해야하는 것 같음

<img width="1109" height="309" alt="2417fd3c-1380-4d0b-ac0f-733e31066f5d" src="https://github.com/user-attachments/assets/9c5dc260-c3db-4e44-bafb-dfc99b3e9458" />

이후 인스턴스 시작




백업 볼트 생성

검색창에 AWS Backup 검색 > 백업 볼트 잠금 > 볼트 잠금 생성

<img width="835" height="754" alt="de1cbd7e-44c8-474e-abbe-616d1ee516a4" src="https://github.com/user-attachments/assets/0cf6d2ae-9da9-4679-b59e-e8cd2bd9f034" />

테스트기 때문에 거버넌스 모드로 1주일 선택하여 생성

백업 계획 > 백업 계획 생성 

<img width="844" height="387" alt="8088cda6-b3be-4b8c-95e2-18d6dcb0c3e7" src="https://github.com/user-attachments/assets/964cbbe0-9aaa-48d8-afeb-51741502b9dc" />

새 계획 수립

<img width="813" height="398" alt="2a01258c-3201-4dd4-a8a5-360e449a9193" src="https://github.com/user-attachments/assets/307363ec-99fe-4118-8bd9-c5472c51fa0e" />

생성해둔 볼트를 지정, 백업 빈도 지정

<img width="813" height="398" alt="2a01258c-3201-4dd4-a8a5-360e449a9193" src="https://github.com/user-attachments/assets/d85b9f57-ed8d-4bc7-bd8c-8674ddd4c62b" />

백업 시간 설정

<img width="800" height="318" alt="29cdf58e-6d2c-45d3-bad0-a58a85d88043" src="https://github.com/user-attachments/assets/8389014b-e8ff-46f9-8084-b83283d3ae32" />

보존기간 설정

<img width="781" height="485" alt="e6c6cb1f-4f90-42f7-9cf3-2560a5c0e394" src="https://github.com/user-attachments/assets/9d698d6c-f8d4-44b2-b5e5-29e1b207c8ce" />

이후 계획 생성

<img width="855" height="601" alt="6267ea55-8f65-49cc-977e-1b04cc6b74b0" src="https://github.com/user-attachments/assets/bfcfd70a-0914-4d7e-92cb-a7e83237d2a7" />

보호된 리소스 메뉴로 이동한 뒤

온디맨드 백업 생성 클릭

<img width="904" height="732" alt="56fc3c7a-7e0e-4114-bd30-bb283adef1d5" src="https://github.com/user-attachments/assets/3f4729e3-4ce0-49c1-a180-dbf1ed968f4f" />

이후 온디맨드 백업 생성 클릭하면 잠시 후 해당 인스턴스의 백업이 완료.


