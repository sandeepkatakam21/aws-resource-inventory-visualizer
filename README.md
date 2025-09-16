# AWS Resource Inventory Visualizer

A comprehensive multi-account AWS resource inventory visualization tool built with React, providing real-time dashboards and insights for cloud infrastructure monitoring and management.

## 🚀 Features

- **Multi-Account Support**: Monitor resources across multiple AWS accounts
- **Real-time Dashboard**: Interactive React-based dashboard with live updates
- **Resource Visualization**: Comprehensive views of EC2, S3, RDS, Lambda, and other AWS services
- **Cost Analytics**: Track and analyze resource costs across accounts
- **Security Insights**: Identify security risks and compliance issues
- **Inventory Reports**: Generate detailed resource inventory reports
- **Custom Filters**: Advanced filtering and search capabilities
- **Export Options**: Export data to CSV, JSON, and PDF formats

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   React UI      │────│   API Gateway    │────│   Lambda        │
│   Dashboard     │    │   REST API       │    │   Functions     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                │                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │   CloudWatch     │    │   AWS APIs      │
                       │   Monitoring     │    │   Multi-Account │
                       └──────────────────┘    └─────────────────┘
```

## 🛠️ Tech Stack

### Frontend
- **React 18+** - Modern UI framework
- **TypeScript** - Type-safe development
- **Material-UI** - Component library
- **Chart.js** - Data visualization
- **React Router** - Navigation
- **Axios** - HTTP client

### Backend
- **AWS Lambda** - Serverless compute
- **API Gateway** - REST API management
- **DynamoDB** - NoSQL database
- **CloudWatch** - Monitoring and logging
- **IAM** - Identity and access management

### Infrastructure
- **AWS CDK/CloudFormation** - Infrastructure as Code
- **S3** - Static website hosting
- **CloudFront** - CDN
- **Route 53** - DNS management

## 📋 Prerequisites

- Node.js 18+ and npm/yarn
- AWS CLI configured with appropriate permissions
- AWS CDK CLI installed
- Docker (optional, for local development)

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/sandeepkatakam21/aws-resource-inventory-visualizer.git
cd aws-resource-inventory-visualizer
```

### 2. Install Dependencies
```bash
# Install frontend dependencies
cd frontend
npm install

# Install backend dependencies
cd ../backend
npm install

# Install infrastructure dependencies
cd ../infrastructure
npm install
```

### 3. Configure AWS Credentials
```bash
aws configure
# Or use environment variables
export AWS_ACCESS_KEY_ID=your-access-key
export AWS_SECRET_ACCESS_KEY=your-secret-key
export AWS_DEFAULT_REGION=us-east-1
```

### 4. Deploy Infrastructure
```bash
cd infrastructure
npx cdk deploy
```

### 5. Start Development Server
```bash
cd ../frontend
npm start
```

## 📁 Project Structure

```
aws-resource-inventory-visualizer/
├── frontend/                 # React dashboard application
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── pages/           # Page components
│   │   ├── services/        # API services
│   │   ├── utils/           # Helper functions
│   │   └── types/           # TypeScript definitions
│   ├── public/             # Static assets
│   └── package.json
├── backend/                 # Lambda functions
│   ├── src/
│   │   ├── handlers/       # Lambda function handlers
│   │   ├── services/       # Business logic
│   │   ├── utils/          # Helper functions
│   │   └── types/          # TypeScript definitions
│   └── package.json
├── infrastructure/          # AWS CDK infrastructure
│   ├── lib/                # CDK stack definitions
│   ├── bin/                # CDK app entry point
│   └── package.json
├── docs/                   # Documentation
└── README.md
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the frontend directory:

```env
REACT_APP_API_URL=https://your-api-gateway-url
REACT_APP_AWS_REGION=us-east-1
REACT_APP_COGNITO_USER_POOL_ID=your-pool-id
REACT_APP_COGNITO_CLIENT_ID=your-client-id
```

### AWS Permissions

Ensure your AWS user/role has the following permissions:
- EC2 read permissions
- S3 read permissions
- RDS describe permissions
- Lambda list/invoke permissions
- CloudWatch read permissions
- Cost Explorer read permissions

## 📊 Dashboard Features

### Resource Overview
- Total resource count by service
- Regional distribution
- Account-wise breakdown
- Cost trends and forecasting

### Detailed Views
- **EC2 Instances**: Status, types, utilization
- **S3 Buckets**: Storage classes, sizes, access patterns
- **RDS Instances**: Engine types, performance metrics
- **Lambda Functions**: Invocation counts, duration, errors
- **Security Groups**: Rules analysis, unused groups

### Alerts and Notifications
- Resource threshold alerts
- Cost anomaly detection
- Security compliance warnings
- Automated email/Slack notifications

## 🧪 Testing

```bash
# Run frontend tests
cd frontend
npm test

# Run backend tests
cd ../backend
npm test

# Run integration tests
npm run test:integration

# Generate coverage report
npm run test:coverage
```

## 🚀 Deployment

### Production Deployment

1. **Configure Production Environment**
   ```bash
   export NODE_ENV=production
   export AWS_PROFILE=production
   ```

2. **Deploy Infrastructure**
   ```bash
   cd infrastructure
   npx cdk deploy --profile production
   ```

3. **Build and Deploy Frontend**
   ```bash
   cd ../frontend
   npm run build
   aws s3 sync build/ s3://your-bucket-name
   ```

### CI/CD Pipeline

The project includes GitHub Actions workflows for:
- Automated testing
- Code quality checks
- Security scanning
- Automated deployment

## 📈 Monitoring and Logging

- **CloudWatch Dashboards**: Infrastructure and application metrics
- **AWS X-Ray**: Distributed tracing
- **Application Logs**: Centralized logging with CloudWatch Logs
- **Error Tracking**: Integration with monitoring services

## 🔒 Security

- **IAM Roles**: Least privilege access
- **VPC**: Network isolation
- **Encryption**: Data encryption at rest and in transit
- **Authentication**: AWS Cognito integration
- **API Security**: Rate limiting and input validation

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an [Issue](https://github.com/sandeepkatakam21/aws-resource-inventory-visualizer/issues)
- Check the [Documentation](docs/)
- Contact: [Your Email]

## 🙏 Acknowledgments

- AWS SDK for JavaScript
- React and Material-UI communities
- Chart.js for data visualization
- AWS CDK team for infrastructure as code

---

⭐ **Star this repository if you find it useful!**
