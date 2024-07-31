## Entity
```
@Entity
@Getter
@Setter
@Builder
@ToString
@NoArgsConstructor
@AllArgsConstructor
```
- EqualsAndHashCode를 제외한 이유 : Entity의 경우 id 를 통해서 비교가 가능합니다. 따라서 IntelliJ 의 기능을 활용하여, EqualsAndHashCode를 작성합니다.

## Dto
```
@Getter
@Builder
@ToString
@NoArgsConstructor
@AllArgsConstructor
```
- Setter 의 경우 DTO는 레이어간 전달 객체이기 때문에 사용의 필요성이 없다고 생각되어 협의 후 제외. (Builder를 사용하여 새 객체를 활용할 것...!)
- Setter 가 필요한 경우 PR 시 코멘트를 남겨둡시다.


## Service / Controller
- `private final` 방식으로 autowired 되는 방식을 사용합니다. 
- 따라서 `@RequiredArgsConstructor` 를 사용합니다.


## 참고링크
[내가 DTO에 @Getter, @Setter를 적용했던 이유](https://velog.io/@kevin_/내가-DTO에-Getter-Setter를-적용시켰던-이유)<br>
[[Spring] ObjectMapper의 동작 방식과 SpringBoot가 제공하는 추가 기능들](https://mangkyu.tistory.com/223)
