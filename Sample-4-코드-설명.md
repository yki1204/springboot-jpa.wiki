# Sample4Controller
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