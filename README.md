# alx-project-0x05-setup
This project is a Next.js-based web application that allows users to generate AI-powered images by providing text prompts. The app interfaces with the GPT-4 Image Generation API to create unique images based on user input. The application features a clean UI with state management, custom hooks, and API integration, while following React best practices.

## Component Organization
- Logical separation of layout and functional components
- Reusable components (ImageCard)
- Proper component typing with TypeScript
## State Management
- Proper use of React hooks (useState, useEffect)
- Custom hook for API calls (useFetchData)
- Type-safe state definitions
## API Handling
- Server-side API route for secure API key usage
- Proper error handling
- Loading states
## Security
- API keys stored in environment variables
- Server-side API calls to protect keys
- Input sanitization (though more could be added)
## UI/UX
- Responsive design with Tailwind CSS
- Loading indicators
- Image gallery with preview functionality
- Clean, intuitive interface
## Type Safety
- TypeScript interfaces for all components and props
- Type-safe API responses
- Generic typing in custom hooks
## Key Features
### Image Generation
- Text prompt input
- API integration with GPT-4 Image Generation
- Loading states during generation
### Image Gallery
- History of generated images
- Thumbnail previews
- Click to view full image
### Responsive UI
- Works on mobile and desktop
- Clean, modern design
- Intuitive navigation
### Custom Hooks
- Reusable data fetching logic
- State management abstraction
- Error handling