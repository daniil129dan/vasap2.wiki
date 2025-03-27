```mermaid
classDiagram
    class Roles {
        <<enumeration>>
        USER = 'user'
        ADMIN = 'admin'
    }

    class Question {
        +id: BigAutoField
        +question_text: CharField(max_length=200)
        +pub_date: DateTimeField("date published")
        +__str__() str
        +was_published_recently() bool
    }

    class Choice {
        +id: BigAutoField
        +question: ForeignKey(Question)
        +choice_text: CharField(max_length=200)
        +votes: IntegerField(default=0)
        +__str__() str
    }

    class User {
        +id: BigAutoField
        +username: CharField(max_length=100)
        +email: EmailField()
        +password_hash: CharField(max_length=64)
        +role: CharField(choices=Roles.choices, default="User")
    }

    Question "1" -- "0..*" Choice: has
    Roles -- User: role
```