# Deployment Guide
## College Management App

This guide covers deployment of both the Flutter mobile app and the Node.js backend API.

---

## Table of Contents
1. [Backend Deployment](#backend-deployment)
2. [Mobile App Deployment](#mobile-app-deployment)
3. [Environment Configuration](#environment-configuration)
4. [CI/CD Setup](#cicd-setup)

---

## Backend Deployment

### Option 1: Deploy to Heroku

#### Prerequisites
- Heroku account
- Heroku CLI installed
- Git repository

#### Steps

1. **Install Heroku CLI**
   ```bash
   # Download from https://devcenter.heroku.com/articles/heroku-cli
   ```

2. **Login to Heroku**
   ```bash
   heroku login
   ```

3. **Create Heroku App**
   ```bash
   cd backend
   heroku create college-management-api
   ```

4. **Set Environment Variables**
   ```bash
   heroku config:set NODE_ENV=production
   heroku config:set MONGODB_URI=your-mongodb-connection-string
   heroku config:set JWT_SECRET=your-secret-key
   heroku config:set CORS_ORIGIN=https://your-app-domain.com
   ```

5. **Add MongoDB Atlas (Recommended)**
   - Create account at https://www.mongodb.com/cloud/atlas
   - Create cluster and database
   - Get connection string
   - Set MONGODB_URI in Heroku config

6. **Deploy**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   heroku git:remote -a college-management-api
   git push heroku main
   ```

7. **Verify Deployment**
   ```bash
   heroku open
   # Visit https://college-management-api.herokuapp.com/health
   ```

---

### Option 2: Deploy to AWS (EC2)

#### Prerequisites
- AWS account
- EC2 instance (Ubuntu 20.04 or later)
- Domain name (optional)

#### Steps

1. **Launch EC2 Instance**
   - Choose Ubuntu Server 20.04 LTS
   - Instance type: t2.micro (free tier) or t2.small
   - Configure security group:
     - SSH (22) from your IP
     - HTTP (80) from anywhere
     - HTTPS (443) from anywhere
     - Custom TCP (3000) from anywhere (for API)

2. **Connect to Instance**
   ```bash
   ssh -i your-key.pem ubuntu@your-ec2-ip
   ```

3. **Install Node.js and PM2**
   ```bash
   # Update system
   sudo apt update && sudo apt upgrade -y

   # Install Node.js
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt install -y nodejs

   # Install PM2 (Process Manager)
   sudo npm install -g pm2

   # Install MongoDB (or use MongoDB Atlas)
   # For local MongoDB:
   wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -
   echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list
   sudo apt update
   sudo apt install -y mongodb-org
   sudo systemctl start mongod
   sudo systemctl enable mongod
   ```

4. **Clone and Setup Application**
   ```bash
   # Install Git
   sudo apt install git -y

   # Clone repository
   git clone your-repo-url
   cd college-management-app/backend

   # Install dependencies
   npm install

   # Create .env file
   nano .env
   # Add:
   # PORT=3000
   # NODE_ENV=production
   # MONGODB_URI=mongodb://localhost:27017/college_management
   # JWT_SECRET=your-secret-key
   # CORS_ORIGIN=*
   ```

5. **Start Application with PM2**
   ```bash
   pm2 start server.js --name college-api
   pm2 save
   pm2 startup
   ```

6. **Setup Nginx Reverse Proxy**
   ```bash
   sudo apt install nginx -y

   # Create Nginx configuration
   sudo nano /etc/nginx/sites-available/college-api

   # Add:
   server {
       listen 80;
       server_name your-domain.com;

       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }

   # Enable site
   sudo ln -s /etc/nginx/sites-available/college-api /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl restart nginx
   ```

7. **Setup SSL with Let's Encrypt**
   ```bash
   sudo apt install certbot python3-certbot-nginx -y
   sudo certbot --nginx -d your-domain.com
   ```

---

### Option 3: Deploy to DigitalOcean

1. **Create Droplet**
   - Choose Ubuntu 20.04
   - Select plan (minimum $6/month)

2. **Follow AWS EC2 steps** (steps 2-7 from above)

---

## Mobile App Deployment

### Android Deployment

#### 1. Build Release APK

```bash
# Generate keystore (first time only)
keytool -genkey -v -keystore ~/college-app-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias college-app

# Create key.properties file in android/ directory
storePassword=your-store-password
keyPassword=your-key-password
keyAlias=college-app
storeFile=/path/to/college-app-key.jks

# Update android/app/build.gradle to use key.properties

# Build release APK
flutter build apk --release

# Or build App Bundle (recommended for Play Store)
flutter build appbundle --release
```

#### 2. Update API Endpoint

Create `lib/config/api_config.dart`:

```dart
class ApiConfig {
  static const String baseUrl = 'https://your-api-domain.com/api';
  // For development: 'http://localhost:3000/api'
  // For production: 'https://college-management-api.herokuapp.com/api'
}
```

#### 3. Upload to Google Play Store

1. Create Google Play Developer account ($25 one-time fee)
2. Create new app in Play Console
3. Upload app bundle (.aab file)
4. Fill in store listing details
5. Submit for review

### iOS Deployment

#### 1. Build iOS App

```bash
# Build iOS app
flutter build ios --release

# Or build IPA
flutter build ipa
```

#### 2. Configure Xcode

1. Open `ios/Runner.xcworkspace` in Xcode
2. Set Bundle Identifier
3. Configure signing with Apple Developer account
4. Update version and build number

#### 3. Upload to App Store

1. Archive in Xcode
2. Upload to App Store Connect
3. Submit for review

---

## Environment Configuration

### Backend Environment Variables

Create `.env` file in `backend/` directory:

```env
# Server
PORT=3000
NODE_ENV=production

# Database
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/college_management

# Security
JWT_SECRET=your-super-secret-jwt-key-minimum-32-characters

# CORS
CORS_ORIGIN=https://your-app-domain.com
```

### Flutter Environment Configuration

Create `lib/config/env.dart`:

```dart
class Env {
  static const String apiBaseUrl = String.fromEnvironment(
    'API_BASE_URL',
    defaultValue: 'https://college-management-api.herokuapp.com/api',
  );
  
  static const bool isProduction = bool.fromEnvironment('dart.vm.product');
}
```

Build with environment:
```bash
flutter build apk --release --dart-define=API_BASE_URL=https://your-api.com/api
```

---

## CI/CD Setup

### GitHub Actions for Backend

Create `.github/workflows/deploy-backend.yml`:

```yaml
name: Deploy Backend

on:
  push:
    branches: [ main ]
    paths:
      - 'backend/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: |
          cd backend
          npm ci
      
      - name: Run tests
        run: |
          cd backend
          npm test
      
      - name: Deploy to Heroku
        uses: akhileshns/heroku-deploy@v3.12.12
        with:
          heroku_api_key: ${{secrets.HEROKU_API_KEY}}
          heroku_app_name: "college-management-api"
          heroku_email: "your-email@example.com"
          appdir: "backend"
```

### GitHub Actions for Flutter

Create `.github/workflows/deploy-flutter.yml`:

```yaml
name: Build Flutter App

on:
  push:
    branches: [ main ]
    tags:
      - 'v*'

jobs:
  build-android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Java
        uses: actions/setup-java@v3
        with:
          distribution: 'zulu'
          java-version: '17'
      
      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.0.0'
      
      - name: Install dependencies
        run: flutter pub get
      
      - name: Build APK
        run: flutter build apk --release
      
      - name: Upload APK
        uses: actions/upload-artifact@v3
        with:
          name: app-release
          path: build/app/outputs/flutter-apk/app-release.apk
```

---

## Monitoring and Maintenance

### Backend Monitoring

1. **PM2 Monitoring**
   ```bash
   pm2 monit
   pm2 logs
   ```

2. **Health Check Endpoint**
   - Monitor: `GET /health`
   - Set up uptime monitoring (UptimeRobot, Pingdom)

3. **Error Tracking**
   - Integrate Sentry or similar service

### Database Backup

```bash
# MongoDB backup script
mongodump --uri="mongodb://localhost:27017/college_management" --out=/backup/$(date +%Y%m%d)

# Restore
mongorestore --uri="mongodb://localhost:27017/college_management" /backup/20240101
```

---

## Security Checklist

- [ ] Use HTTPS for all API endpoints
- [ ] Set strong JWT_SECRET (minimum 32 characters)
- [ ] Enable CORS only for trusted domains
- [ ] Use environment variables for sensitive data
- [ ] Implement rate limiting
- [ ] Regular security updates
- [ ] Database connection encryption
- [ ] Input validation on all endpoints
- [ ] SQL injection prevention (if using SQL)
- [ ] XSS protection

---

## Troubleshooting

### Backend Issues

**Port already in use:**
```bash
# Find process using port 3000
lsof -i :3000
# Kill process
kill -9 <PID>
```

**MongoDB connection error:**
- Check MONGODB_URI in .env
- Verify MongoDB is running
- Check firewall rules

### Flutter Build Issues

**Gradle build failed:**
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter build apk
```

---

## Support

For deployment issues, check:
- Application logs: `pm2 logs` or `heroku logs --tail`
- Server logs: `/var/log/nginx/error.log`
- Flutter build logs: Check console output

