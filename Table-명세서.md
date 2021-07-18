### BaseEntity  
* createdAt  
* updatedAt

### Comment extends BaseEntity
* id
* content
* isDeleted
* card_id
* user_id

### Card extends BaseEntity
* id
* question
* answer
* isDeleted
* workbook_id
* user_id
* encounter_count
* isNextQuiz
* isBookmark
// List<Comment>

### Workbook extends BaseEntity
* id
* name
* isDeleted
* user_id
* isPublic

### workbook_tag
* workbookId
* tagId

### Tag extends BaseEntity
* id
* name - length:20
// 영어 - 태그는 무조건 소문자로

### User extends BaseEntity
* id
* name
* github_id
* profile_url
// List<Workbook>
// List<Card>