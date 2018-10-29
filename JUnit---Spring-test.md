#### Setting system properties in tests (Spring)

```java
@RunWith(SpringRunner::class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles(EnvironmentProfile.LOCAL)
@TestPropertySource(properties = ["management.port=9994"])
class PreconditionRestControllerIT {

}
```