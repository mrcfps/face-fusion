# Face Fusion (face_compound)

A React-based web application that allows users to merge their faces into various themed scenes (e.g., historical dynasties).

## 🚀 Features

- **Face Fusion**: Intelligently merge uploaded user faces with predefined scene templates.
- **Scene Selection**: Interactive carousel to choose from different themes and backgrounds using Swiper.
- **Image Processing**: Built-in image uploading and handling.
- **Responsive Design**: Optimized for various screen sizes using Ant Design components.
- **Dockerized**: Ready for containerized deployment.

## 🛠️ Tech Stack

- **Frontend**: React, Ant Design, Swiper, jQuery.
- **Build Tools**: Webpack, Babel.
- **Deployment**: Docker, Fabric (Python), Nginx.
- **Storage**: Aliyun OSS (Object Storage Service).

## 🏃 Getting Started

### Prerequisites

- Node.js (v8 or later recommended)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd face_compound
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

### Running Locally

To start the development server:
```bash
npm start
```
The application will be available at `http://localhost:3000`.

### Building for Production

To create an optimized production build:
```bash
npm run build
```
The output will be in the `build/` directory.

## 🚢 Deployment

The project includes a `fabfile.py` for automated deployment using Fabric.

### Deployment Commands

- **Build and Upload**: `fab build` - Builds the project, uploads static assets to Aliyun OSS, and replaces links in `index.html`.
- **Deploy**: `fab deploy` - Orchestrates the full process: building, pushing the Docker image, and redeploying the container on the remote server.

### Docker

You can also build and run the Docker container manually:

```bash
docker build -t face-fusion .
docker run -d -p 10000:80 face-fusion
```

## ⚙️ Configuration

- **OSS Configuration**: Static assets are hosted on Aliyun OSS. Update `src/util/index.js` and `fabfile.py` with your bucket details.
- **API Endpoint**: The face fusion API is currently configured to `http://face-fusion.leanapp.cn`.
- **Nginx**: Production Nginx configuration can be found in `config/nginx.conf`.
