## 문제점

현재 Entity는 구멍난 투명한 상자와 갔다. 형태는 어느 정도 갖췄지만 내부를 누구나 볼 수 있고 누구나 접근이 가능하다. 게다가 상자 안에 있어야할 것들이 밖에 나와있는 상태이다. 이제 Entity의 내용물을 다시 담고 구멍을 막고, 상자를 칠하는 과정이 필요하다. 즉, 리팩토링 과정을 통해 은닉성과 응집성을 향상 시킬 필요가 있다.

## 분석

- 필드에 대한 접근은 private, @Getter로 규칙적이었다.
- 메서드의 경우 근거없이 public으로 선언되어 접근 제한없이 노출된 상태였다.
- 서비스 계층과 도메인의 역할이 섞여있어 응집성이 떨어진다.
- 생성자의 경우 매개변수에 대한 의존성이 높다고 판단된다.
- 메서드의 역할이 명확하지 않고 기능이 섞여있다.
- Annotation 사용에 대한 근거가 부족하다.

## 리팩토링 목표

- Annotation, Field, Method 구현에 대한 이유를 최대한 명확하게 한다.
- Method의 기능을 명확히 구분한다.
- 서비스 계층의 기능과 도메인의 기능을 명확히 구분하다.

## Entity 리팩토링 상세 과정

- [OrderItem](https://develop-library.tistory.com/79)
- [Order](https://develop-library.tistory.com/80)
- [Member](https://develop-library.tistory.com/81)
- [Product](https://develop-library.tistory.com/84)
- [Category](https://develop-library.tistory.com/82)
- [CategoryItem](https://develop-library.tistory.com/83)