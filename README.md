# RememberMe - Learning Resources Manager

A Vue.js application for managing and organizing your learning resources. Keep track of useful links, tutorials, documentation, and other educational materials in one convenient place.

## 🚀 Features

- **Resource Management**: Add, view, and delete learning resources
- **Organized Storage**: Keep all your learning materials in one place
- **Easy Navigation**: Switch between viewing stored resources and adding new ones
- **Form Validation**: Input validation ensures all required fields are filled
- **Responsive Design**: Clean, modern interface that works on all devices
- **Quick Access**: Direct links to your saved resources

## 📋 What You Can Store

Each learning resource includes:

- **Title**: Name of the resource
- **Description**: Brief explanation of what the resource contains
- **Link**: Direct URL to access the resource

## 🛠️ Built With

- **Vue 3** - Progressive JavaScript framework
- **Vite** - Fast build tool and development server
- **Modern JavaScript** - ES6+ features and modules

## 📦 Project Structure

```
learning-resources/
├── src/
│   ├── App.vue                 # Main application component
│   └── main.js                 # Application entry point
├── components/
│   ├── layouts/
│   │   └── TheHeader.vue       # Application header
│   ├── LearningResource/
│   │   ├── AddResource.vue     # Form for adding new resources
│   │   ├── LearningResource.vue # Individual resource display
│   │   ├── StoredResources.vue # List of all resources
│   │   └── TheResource.vue     # Main resource management component
│   └── UI/
│       ├── BaseButton.vue      # Reusable button component
│       ├── BaseCard.vue        # Reusable card component
│       └── BaseDialog.vue      # Modal dialog component
├── public/
└── index.html
```

## 🚀 Getting Started

### Prerequisites

- Node.js (^20.19.0 || >=22.12.0)
- npm or yarn

### Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd learning-resources
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

## 📝 Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally

## 🎯 How to Use

1. **View Resources**: The app starts on the "Stored Resources" tab where you can see all your saved learning materials
2. **Add New Resource**: Click "Add Resource" to switch to the form where you can add new learning materials
3. **Fill the Form**: Enter a title, description, and link for your resource
4. **Save**: Click "Add Resource" to save it to your collection
5. **Access Resources**: Click "View Resource" on any item to open the link in a new tab
6. **Delete Resources**: Use the "Delete" button to remove resources you no longer need

## 🎨 UI Components

The app uses a modular component architecture with reusable UI elements:

- **BaseCard**: Provides consistent card styling throughout the app
- **BaseButton**: Customizable button with different modes (default, flat)
- **BaseDialog**: Modal dialog for error messages and confirmations

## 🔧 Configuration

### Recommended IDE Setup

- [VSCode](https://code.visualstudio.com/)
- [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (disable Vetur if installed)

### Vite Configuration

See [Vite Configuration Reference](https://vite.dev/config/) for customization options.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🎓 Learning Objectives

This project demonstrates:

- Vue 3 Composition API and Options API
- Component communication (props, inject/provide)
- Form handling and validation
- Dynamic component rendering
- State management
- Modern JavaScript ES6+ features
- Vite build tooling

Perfect for developers learning Vue.js or looking for a practical example of a resource management application!
