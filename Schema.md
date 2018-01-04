# Database Schema

### users 
#### column name: data type;  details 
* id:  integer; not null, primary key
* username: string; not null, indexed
* email: string; not null, indexed, unique
* image_url: string; not null
* description: text
* password_digest: string; not null
* session_token: string; not null, indexed, unique
* created_at: datetime; not null
* updated_at: datetime; not null

### sitters
#### column name: data type;  details 
* id:  integer; not null, primary key
* sittername: string; not null
* location: string; not null, indexed
* image_url: string; not null
* rates: float; not null
* description: text
* lat: float, not null
* long: float, not null

* created_at: datetime; not null
* updated_at: datetime; not null

### bookings
#### column name: data type;  details 
* id:  integer; not null, primary key
* sitter_id: integer; not null, indexed, foreign key
* user_id: integer; not null, indexed, foreign key
* rate: integer; not null, 
* start_date: datetime; not null
* end_date: datetime; not nul
* created_at: datetime; not null
* updated_at: datetime; not null

### favorites
#### column name: data type;  details 
* id:  integer; not null, primary key
* sitter_id: integer; not null, indexed, foreign key
* user_id: integer; not null, indexed, foreign key
* created_at: datetime; not null
* updated_at: datetime; not null

<br></br>
* user_id references users
* sitter_id references sitters
* index on [:sitter_id, :user_id], unique: true
