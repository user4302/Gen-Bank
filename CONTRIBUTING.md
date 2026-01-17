# Contributing to GenBank

Thank you for your interest in contributing to GenBank! This document provides guidelines and information for contributors.

## Getting Started

### Prerequisites

- Node.js 16.0 or higher
- npm or yarn package manager
- Basic knowledge of React.js and Tailwind CSS
- Familiarity with Git version control

### Development Setup

1. Fork the repository on GitLab
2. Clone your fork locally:
```bash
git clone https://gitlab.com/[your-username]/coding/react-js/gen-bank.git
cd gen-bank
```

3. Install dependencies:
```bash
npm install
```

4. Start the development server:
```bash
npm run dev
```

## Contribution Guidelines

### Code Style

- Use functional components with React hooks
- Follow the existing component structure and naming conventions
- Use Tailwind CSS classes for styling
- Keep components small and focused on single responsibilities
- Use descriptive variable and function names

### Component Structure

Follow the existing pattern:
```jsx
import React from 'react';
import styles from '../style';

const ComponentName = () => (
  // JSX content
);

export default ComponentName;
```

### Submitting Changes

1. Create a new branch for your feature or bugfix:
```bash
git checkout -b feature/your-feature-name
```

2. Make your changes and test thoroughly
3. Commit your changes with a descriptive message:
```bash
git commit -m 'feat: add new feature description'
```

4. Push to your fork:
```bash
git push origin feature/your-feature-name
```

5. Create a Merge Request on GitLab

## Communication

**Important:** All communication regarding contributions should happen through GitLab Issues and Merge Requests. Please do not email maintainers directly.

- For questions: Open an issue on GitLab Issues
- For bug reports: Open an issue with detailed reproduction steps
- For feature requests: Open an issue describing the proposed feature
- For code discussions: Use Merge Request comments

## Code Review Process

1. All submissions require review before merging
2. Maintainainers will review your code for:
   - Code quality and style consistency
   - Functionality and performance
   - Responsive design considerations
   - Accessibility standards

3. Address review feedback promptly
4. Once approved, your changes will be merged

## Testing

While this project doesn't currently have automated tests, please:
- Test your changes manually in different browsers
- Verify responsive behavior on mobile and desktop
- Check for any console errors
- Ensure existing functionality remains intact

## Release Process

Releases are managed by the project maintainers. Version updates follow semantic versioning (MAJOR.MINOR.PATCH).

## Questions?

For any questions about contributing, please open an issue on GitLab Issues: https://gitlab.com/user4302_Projects/coding/react-js/gen-bank/-/issues
