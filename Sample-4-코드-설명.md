## Sample4Controller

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