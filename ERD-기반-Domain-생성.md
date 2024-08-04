## ERD
![](https://private-user-images.githubusercontent.com/67899934/354913667-b9097b28-a2dc-45f5-a6c1-f75277471c4d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjI3ODc3ODUsIm5iZiI6MTcyMjc4NzQ4NSwicGF0aCI6Ii82Nzg5OTkzNC8zNTQ5MTM2NjctYjkwOTdiMjgtYTJkYy00NWY1LWE2YzEtZjc1Mjc3NDcxYzRkLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MDQlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODA0VDE2MDQ0NVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTE2YzQzM2U3NjAxYWIxYzg0MjJmNmY4ZTc3ZTEyY2MxMDYwOTRhM2ZhYmQwNmE4MzAzNzliMGRmMGFkNjkwMjMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.HVmjcOprr-vcEQD663Gdz3UecE9jClcjuT6BbLj5rz4)

<br/>
<br/>

## Domain
### Company (회사)

```
@Table(name = "company")
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Entity
public class Company {

    // 회사 ID
    @Id
    @Column(name = "comp_id", updatable = false)
    private String comp_id;

    // 회사명
    @Column(name = "comp_name", nullable = false)
    private String comp_name;

    // 국가
    @Column(name = "country", nullable = false)
    private String country;

    // 지역
    @Column(name = "region", nullable = false)
    private String region;

    // 빌더 패턴으로 객체 생성
    @Builder
    public Company(String comp_id, String comp_name, String country, String region) {
        this.comp_id = comp_id;
        this.comp_name = comp_name;
        this.country = country;
        this.region = region;
    }

    public void update(String country, String region) {
        this.country = country;
        this.region = region;
    }
}
```

<br/>

### Recruitment (채용공고)
```
@Table(name = "recruitment")
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Entity
public class Recruitment {

    // 채용공고 ID
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY) // 기본키를 자동으로 1씩 증가
    @Column(name = "rc_id")
    private Long rc_id;

    // 채용포지션
    @Column(name = "position", nullable = false)
    private String position;

    // 채용보상금
    @Column(name = "reward", nullable = false)
    private Long reward;

    // 채용내용
    @Column(name = "details", nullable = false)
    private String details;

    // 사용기술
    @Column(name = "stack", nullable = false)
    private String stack;

    // 빌더 패턴으로 객체 생성
    @Builder
    public Recruitment(Long rc_id, String position, Long reward, String details, String stack) {
        this.rc_id = rc_id;
        this.position = position;
        this.reward = reward;
        this.details = details;
        this.stack = stack;
    }

    // 채용공고 ID 제외 모두 변경 가능
    public void update(String position, Long reward, String details, String stack) {
        this.position = position;
        this.reward = reward;
        this.details = details;
        this.stack = stack;
    }
}
```
<br/>

### User (사용자)
```
@Table(name = "user")
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Entity
public class User {

    // 사용자_ID
    @Id
    @Column(name = "user_id", updatable = false)
    private String user_id;

    // 사용자명
    @Column(name = "user_name", nullable = false)
    private String user_name;

    // 빌더 패턴으로 객체 생성
    @Builder
    public User(String user_id, String user_name) {
        this.user_id = user_id;
        this.user_name = user_name;
    }

    // 사용자명 변경
    public void update(String user_name) {
        this.user_name = user_name;
    }
}
```