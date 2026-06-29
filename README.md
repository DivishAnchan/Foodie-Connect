# FlavorHub - Food Recipe Sharing Platform

A full-stack MERN (MongoDB, Express, React, Node.js) application that allows food enthusiasts to discover, share, and explore delicious recipes from around the world. Users can register, upload their recipes, browse recipes shared by others, and interact with a growing community of food lovers.

## Features

### For Users

* 🍲 **Recipe Sharing**: Create and share your favorite food recipes.
* 🔍 **Recipe Discovery**: Browse and search recipes by name, category, or ingredients.
* 👤 **User Registration & Login**: Secure authentication system for users.
* 📝 **Recipe Management**: Add, edit, and delete your own recipes.
* 🖼️ **Image Uploads**: Upload images for recipes.
* ❤️ **Favorite Recipes**: Save recipes for quick access.
* 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices.

### General

* 🔐 **Authentication System**: Secure login and registration using JWT.
* 🎨 **Modern UI**: Clean and user-friendly interface.
* ⚡ **Fast Performance**: Optimized frontend and backend architecture.

## Tech Stack

* **Frontend**: React.js, Next.js, CSS3, Axios
* **Backend**: Node.js, Express.js
* **Database**: MongoDB with Mongoose
* **Authentication**: JWT (JSON Web Tokens), bcryptjs
* **API**: RESTful API

## Project Structure

```text
FlavorHub/
├── Backend/
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── recipeController.js
│   │   └── userController.js
│   ├── models/
│   │   ├── User.js
│   │   └── Recipe.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── recipeRoutes.js
│   │   └── userRoutes.js
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
└── README.md
```

## Installation & Setup

### Prerequisites

* Node.js (v18 or higher)
* MongoDB (Local or MongoDB Atlas)
* npm or yarn

### Backend Setup

```bash
cd Backend
npm install
npm run dev
```

Create a `.env` file:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/flavorhub
JWT_SECRET=your-secret-key
```

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

The frontend runs on:

```text
http://localhost:3000
```

The backend runs on:

```text
http://localhost:5000
```

## API Endpoints

### Authentication

* `POST /api/auth/register` - Register a new user
* `POST /api/auth/login` - Login user
* `GET /api/auth/me` - Get current user

### Recipes

* `GET /api/recipes` - Get all recipes
* `GET /api/recipes/:id` - Get recipe details
* `POST /api/recipes` - Create a new recipe
* `PUT /api/recipes/:id` - Update a recipe
* `DELETE /api/recipes/:id` - Delete a recipe
* `GET /api/recipes/search` - Search recipes

## Database Collections

### Users Collection

* name
* email
* password
* profileImage

### Recipes Collection

* title
* description
* ingredients
* instructions
* category
* image
* createdBy
* createdAt

## Security Features

* Password hashing using bcryptjs
* JWT authentication
* Protected routes
* Input validation

## Future Enhancements

* Recipe ratings and reviews
* Comments system
* Like and share functionality
* AI recipe recommendations
* Social media integration
* Admin dashboard
* Video recipe uploads

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature-name`)
3. Commit your changes (`git commit -m 'Add feature'`)
4. Push to the branch (`git push origin feature-name`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.

## Support

For support, open an issue in the repository or contact the development team.
