# Social Chat App

A comprehensive social media application combining features from Instagram, WhatsApp, and Snapchat.

## Features

### Instagram-like Features
- 📸 Photo and video posts
- ❤️ Like and comment system
- 📱 Feed with posts from followed users
- 👤 User profiles

### WhatsApp-like Features
- 💬 Real-time messaging
- 👥 One-on-one and group chats
- 📷 Image and video sharing in chats
- ⏱️ Disappearing messages

### Snapchat-like Features
- 📖 Stories (24-hour expiration)
- 🎨 Snapchat lens filters (Sepia, Black & White, Vintage, Bright, Dark)
- 👁️ Story views tracking
- ⏰ Ephemeral content

## Tech Stack

### Backend
- **Spring Boot 3.1.5** - Java framework
- **Java 17** - Programming language
- **MySQL** - Database
- **Spring Security** - Authentication & Authorization
- **JWT** - Token-based authentication
- **WebSocket (STOMP)** - Real-time messaging
- **JUnit 5** - Testing framework
- **Maven** - Build tool

### Frontend
- **React 18** - UI library
- **JavaScript** - Programming language
- **Tailwind CSS** - Styling framework
- **Axios** - HTTP client
- **SockJS & STOMP** - WebSocket client

## Prerequisites

- Java 17 or higher
- Maven 3.6+
- Node.js 16+ and npm
- MySQL 8.0+
- IDE (IntelliJ IDEA, Eclipse, or VS Code)

## Setup Instructions

### 1. Database Setup

Create a MySQL database:
```sql
CREATE DATABASE social_chat_db;
```

Update `backend/src/main/resources/application.properties` with your MySQL credentials:
```properties
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 2. Backend Setup

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

The backend will run on `http://localhost:8080`

### 3. Frontend Setup

```bash
cd frontend
npm install
npm start
```

The frontend will run on `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login

### Posts
- `GET /api/posts/feed` - Get feed posts
- `POST /api/posts` - Create a post
- `GET /api/posts/{id}` - Get post by ID
- `POST /api/posts/{id}/like` - Like/unlike a post
- `POST /api/posts/{id}/comment` - Add a comment

### Chat
- `GET /api/chat` - Get user chats
- `POST /api/chat/{userId}` - Get or create chat with user
- `GET /api/chat/{chatId}/messages` - Get chat messages
- `POST /api/chat/{chatId}/message` - Send a message

### Stories
- `GET /api/stories/feed` - Get feed stories
- `POST /api/stories` - Create a story
- `POST /api/stories/{id}/view` - View a story

### Filters
- `POST /api/filters/apply` - Apply filter to image

### File Upload
- `POST /api/upload/image` - Upload image
- `POST /api/upload/video` - Upload video

## Testing

Run backend tests:
```bash
cd backend
mvn test
```

## Project Structure

```
.
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/socialchat/
│   │   │   │   ├── config/          # Configuration classes
│   │   │   │   ├── controller/      # REST controllers
│   │   │   │   ├── entity/          # JPA entities
│   │   │   │   ├── repository/     # Data repositories
│   │   │   │   ├── service/         # Business logic
│   │   │   │   ├── security/        # Security configuration
│   │   │   │   └── dto/             # Data transfer objects
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/                    # JUnit tests
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── components/              # React components
│   │   ├── pages/                   # Page components
│   │   ├── context/                 # React context
│   │   ├── services/                # API services
│   │   └── App.js
│   └── package.json
└── README.md
```

## Features in Detail

### User Authentication
- JWT-based authentication
- Secure password hashing with BCrypt
- Protected routes

### Real-time Messaging
- WebSocket connection for instant messaging
- Typing indicators support
- Message read receipts

### Stories
- 24-hour expiration
- Filter support (Snapchat lens-like)
- View tracking

### Responsive Design
- Mobile-first approach
- Tailwind CSS for styling
- Works on all screen sizes

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

MIT License

## Author

Created as a comprehensive social media application combining Instagram, WhatsApp, and Snapchat features.

"# palagalam" 
