### this 키워드
1. this는 자기 자신 객체를 지정할 때 사용하는 키워드이다.
2. this. 을 사용하면 동일 클래스 내의 멤버변수, 메서드를 참조할 수 있다.
3. this()를 사용하면 생성자 내부에서 자신의 다른 생성자를 호출할 수 있다.

```
package this_.basic;

public class Person {

	String name;
	int age;
	
	Person(String name, int age) {
		this.name = name; // 멤버변수 참조
		this.age = age;
//		System.out.println(this.info()); // 메서드 참조
	}
	Person(String name) {
//		this.name = name;
//		this.age = 1;
		this(name, 1); // Person(String name, int age) 생성자를 호출
	}                      
	
	Person() {
//		this.name = "이름x";
//		this.age = 1;
		this("이름x", 1);
	}
	
	String info() {
		return "이름: " + name + " 나이: " + age;
	}
}

```