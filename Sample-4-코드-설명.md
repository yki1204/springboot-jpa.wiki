## Sample4Controller.java

```java
@RestController
@AllArgsConstructor
public class Sample4Controller {

	private Sample4Service sample4Service;

	@GetMapping("/sample4/members")
	public List<MemberDTO> retrieveMemberList(){
		return sample4Service.retrieveMemberList();
	}

}
```

* Restful API를 제공하고 결과를 Json형태로 response 하기 위해 @RestController 어노테이션 사용
* 생성자 방식으로 Sample4Service Bean을 주입받기 위해 클래스 상단에 Lombok의 @AllArgsConstructor 추가

## Sample4Service.java

```java
@Service
@AllArgsConstructor
public class Sample4Service {
	
	private Sample4Repository sample4Repository;
	
	public List<MemberDTO> retrieveMemberList() {
		
		List<Member> memberList = sample4Repository.findAll();
		
		List<MemberDTO> memberDTOList = new ArrayList<MemberDTO>();
		
		//List<Member> -> List<MemberDTO>
		memberDTOList = memberList.stream().map(e -> {
						MemberDTO memberDTO = new MemberDTO();
						memberDTO.setId(e.getId());
						memberDTO.setName(e.getName());
						memberDTO.setAge(e.getAge());
						memberDTO.setCompanyName(e.getCompany().getName());
										
						return memberDTO;
					}
		).collect(Collectors.toList());
		
		return memberDTOList;
	}	
}
```

* Spring 기반 컴포넌트 식별을 위해 @Service 어노테이션 추가
* 동일하게 생성자 방식으로 Sample4Repository Bean을 주입받기 위해 클래스 상단에 Lombok의 @AllArgsConstructor 추가
* 전체 조회를 위해 JpaRepository의 기본 API인 findAll()을 사용
* 이때, 영속성이 부여된 Member Entity의 List 형태로 결과가 반환되는데 Controller로 전달할때는 안전하게 별도 객체인 DTO로 전환하여 리턴함
* 전환 로직은 stream을 사용하여 구현

## Sample4Repository.java

```java
public interface Sample4Repository extends JpaRepository<Member, Long>{

}
```

## Member.java

```java
@Entity
@Table(name = "member")
@Getter
public class Member {
	
	@Id
	private long id;
	
	private String name;
	
	private int age;
	
	@ManyToOne
	@JoinColumn(name = "company_id")
	private Company company;
	
}
```

* JPA Entity임을 알리기 위해 @Entity 어노테이션과 DB 테이블과 매핑하기 위한 @Table 어노테이션 추가
* Entity는 영속성이 부여된 객체임으로 불변객체로 사용하기 위해 Setter는 정의하지 않고 Getter만 정의함
* 식별자 @Id 추가
* Company Entity와 연관관계를 매핑하기 위해 @ManyToOne으로 Company 필드를 추가함(조회시 Company.name 속성 사용)

## Member.java

```java
@Entity
@Table(name = "company")
@Getter
public class Company {
	
	@Id
	private long id;
	
	private String name;
	
}
```

## MemberDTO.java

```java
@Data
public class MemberDTO {
	
	private long id;
	
	private String Name;
	
	private int age;
	
	private String CompanyName;
	
}
```
