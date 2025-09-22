# TeleChatX Setup Guide

## Environment Configuration

### 1. Create Frontend Environment File
Create a `.env` file in the root directory with:
```env
# Frontend Environment Variables
VITE_API_URL=http://localhost:3000/api
VITE_SOCKET_URL=http://localhost:3000
```

### 2. Create Backend Environment File
Create a `.env` file in the `server/` directory with:
```env
# Server Environment Variables

# Server Configuration
NODE_ENV=development
PORT=3000
CLIENT_URL=http://localhost:5173

# Database
MONGODB_URI=mongodb://localhost:27017/telechatx

# JWT Secrets (Generate strong secrets for production)
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_REFRESH_SECRET=your-super-secret-refresh-key-change-this-in-production

# File Storage (MinIO)
MINIO_ENDPOINT=localhost
MINIO_PORT=9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=telechatx-media

# Email Configuration (Optional - for password reset)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
FROM_EMAIL=noreply@telechatx.com

# Push Notifications (Web Push)
# Generate these using: npx web-push generate-vapid-keys
VAPID_PUBLIC_KEY=your-vapid-public-key
VAPID_PRIVATE_KEY=your-vapid-private-key

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

## Prerequisites

### Required Software
1. **Node.js** (v18 or higher)
2. **MongoDB** (v7.0 or higher)
3. **MinIO** (for file storage)

### Optional Software
- **Docker & Docker Compose** (for containerized setup)

## Running the Application

### Option 1: Manual Setup (Recommended for Development)

#### 1. Install Dependencies
```bash
# Install frontend dependencies
npm install

# Install backend dependencies
cd server
npm install
cd ..
```

#### 2. Start MongoDB
```bash
# Using MongoDB service
sudo systemctl start mongod

# Or using Docker
docker run -d -p 27017:27017 --name mongodb mongo:7.0
```

#### 3. Start MinIO (File Storage)
```bash
# Using Docker
docker run -d -p 9000:9000 -p 9001:9001 \
  --name minio \
  -e MINIO_ACCESS_KEY=minioadmin \
  -e MINIO_SECRET_KEY=minioadmin \
  minio/minio server /data --console-address ":9001"
```

#### 4. Start Backend Server
```bash
cd server
npm run dev
```

#### 5. Start Frontend (in new terminal)
```bash
npm run dev
```

### Option 2: Docker Compose (Full Stack)

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

## Access Points

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3000/api
- **API Documentation**: http://localhost:3000/docs
- **MinIO Console**: http://localhost:9001 (admin/minioadmin)

## Project Limitations & Requirements

### Current Limitations

1. **WebRTC Calls**: 
   - Requires HTTPS in production
   - Needs STUN/TURN servers for NAT traversal
   - Limited to modern browsers

2. **File Storage**:
   - MinIO required for media uploads
   - No automatic image resizing/optimization
   - File size limits (50MB per request)

3. **Real-time Features**:
   - Socket.IO dependency
   - Requires persistent connection
   - May have issues with corporate firewalls

4. **Push Notifications**:
   - Requires VAPID keys
   - Only works with HTTPS
   - Limited browser support

5. **Email Features**:
   - SMTP configuration required
   - Gmail requires app passwords
   - No email templates included

### System Requirements

#### Minimum Requirements
- **RAM**: 4GB
- **Storage**: 2GB free space
- **CPU**: 2 cores
- **Network**: Stable internet connection

#### Recommended for Production
- **RAM**: 8GB+
- **Storage**: 20GB+ (for media files)
- **CPU**: 4+ cores
- **Database**: MongoDB Atlas or dedicated server
- **CDN**: For media delivery
- **Load Balancer**: For scaling

### Security Considerations

1. **Environment Variables**:
   - Never commit .env files
   - Use strong JWT secrets
   - Rotate secrets regularly

2. **Database**:
   - Enable authentication
   - Use connection encryption
   - Regular backups

3. **File Storage**:
   - Secure MinIO with proper access policies
   - Implement file type validation
   - Scan uploads for malware

4. **API Security**:
   - Rate limiting enabled
   - CORS properly configured
   - Input validation required

### Production Deployment Notes

1. **HTTPS Required**: For WebRTC calls and push notifications
2. **Environment Variables**: Must be set in production environment
3. **Database**: Use MongoDB Atlas or dedicated server
4. **File Storage**: Use cloud storage (AWS S3, Google Cloud, etc.)
5. **Monitoring**: Implement logging and error tracking
6. **Scaling**: Consider horizontal scaling for high traffic

## Troubleshooting

### Common Issues

1. **Port Conflicts**: Ensure ports 3000, 5173, 27017, 9000 are available
2. **MongoDB Connection**: Check if MongoDB is running and accessible
3. **MinIO Issues**: Verify MinIO is running and accessible
4. **CORS Errors**: Check CLIENT_URL in server .env file
5. **Socket Connection**: Ensure both frontend and backend are running

### Development Tips

1. **Hot Reload**: Both frontend and backend support hot reload
2. **API Testing**: Use the Swagger docs at /docs
3. **Database**: Use MongoDB Compass for database management
4. **File Storage**: Use MinIO console for file management
5. **Logs**: Check console logs for debugging

## Next Steps

1. Set up environment files
2. Install dependencies
3. Start required services (MongoDB, MinIO)
4. Run the application
5. Test basic functionality
6. Configure additional services as needed



