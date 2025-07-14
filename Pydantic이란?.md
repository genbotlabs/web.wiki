# Pydantic이란?
데이터의 유효성 검사와 설정 관리를 위해 사용하는 라이브러리로, Python의 "Py"와 "pedantic"(지나치게 규칙을 따지는)의 합성어 

## Pydantic 핵심 개념
> Type Hinting을 활용해 데이터의 유효성을 검사할 수 있고, 주어진 데이터가 유효하지 않으면 명확한 오류 메시지를 반환해 데이터 검증을 자연스럽게 진행할 수 있음

- `타입 검증`: 입력된 데이터가 지정한 타입과 일치하는지 자동으로 검사
- `자동 형 변환`: 문자열 '123'이 들어온다면 자동으로 int 타입으로 변환
- `기본 값 설정`: 필드에 default 값 설정이 가능
- `복잡한 데이터 구조 지원`: 리스트, 딕셔너리, 중첩 모델 등 다양한 구조를 지원
- `사용자 정의 유효성 검사`: validator 데코레이터로 커스텀 검증 로직 추가가 가능
- `데이터 직렬화/역직렬화`: json으로 변환하는 것은 직렬화, python 객체로 변환하는 것은 역직렬화

## Pydantic 사용 방법
<pre>
<code>
from pydantic import BaseModel, EmailStr

class User(BaseModel):
    id: int
    name: str = "Anonymous"   # 기본값 설정
    email: EmailStr           # 이메일 형식이 아닌 데이터는 오류 발생   
    age: Optional[int] = None # 선택적 필드 

try:
    user = User(id=1, name="hyeon", email="invalid-email")
except ValueError as e:
    print(e)

class Product(BaseModel):
    name: str
    price: float

    # 가격이 0보다 커야 한다는 조건 추가
    @field_validator("price")
    def price_must_be_positive(cls, v):
        if v <= 0:
            raise ValueError("Price must be greater than 0")
        return v

try:
    product = Product(name="Laptop", price=-1000)
except ValueError as e:
    print(e)
</code>
</pre>
