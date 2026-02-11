# 🌐 API GATEWAY - Cổng Giao Tiếp Trung Tâm Hệ Thống SmartBuy

---

## 📊 MÔ TẢ CHO SLIDE POWERPOINT

### **API Gateway - Single Entry Point**

**Định nghĩa:**
> API Gateway là **điểm vào duy nhất** (Single Entry Point) của hệ thống, đóng vai trò trung gian giữa Client (Web/Mobile) và các Backend Microservices.

**Chức năng chính:**
- 🔀 **Routing & Proxy**: Định tuyến request đến đúng microservice
- 🔐 **Authentication**: Xác thực JWT token, bảo mật endpoint
- 🛡️ **Rate Limiting**: Chống DDoS, giới hạn 500 requests/phút
- 🔗 **CORS Management**: Quản lý Cross-Origin Resource Sharing
- 📝 **Logging**: Ghi nhận mọi request/response để audit
- ⚡ **Load Balancing**: Cân bằng tải giữa các service

**Lợi ích:**
- ✅ Client chỉ cần biết 1 URL duy nhất
- ✅ Bảo mật tập trung, dễ quản lý
- ✅ Giảm coupling giữa Frontend và Backend
- ✅ Dễ scale và thêm service mới

**Công nghệ:**
- Node.js + TypeScript + Express
- http-proxy-middleware (Reverse Proxy)
- JWT Authentication
- Helmet + Rate Limit (Security)

---

## 📂 VỊ TRÍ CÁC CHỨC NĂNG TRONG CODE

### **Cấu trúc thư mục:**
```
server/api-gateway/
├── src/
│   ├── server.ts              ← File chính - Entry point
│   ├── middleware/
│   │   └── auth.ts            ← Authentication middleware
│   └── routes/
│       └── proxyRoutes.ts     ← Routing & Proxy configuration
├── package.json               ← Dependencies
├── tsconfig.json              ← TypeScript config
└── .env                       ← Environment variables
```

### **Chi tiết từng chức năng:**

#### 1. 🛡️ **Security (Helmet)** - `server.ts` (dòng 17)
```typescript
app.use(helmet());
```
- **File:** `src/server.ts`
- **Vị trí:** Ngay sau khi khởi tạo Express app
- **Chức năng:** Tự động thêm HTTP security headers
- **Package:** `helmet`

---

#### 2. 🛡️ **Rate Limiting** - `server.ts` (dòng 18-27)
```typescript
app.use(rateLimit({ 
  windowMs: 60 * 1000,   // 1 phút
  max: 500,              // 500 requests
  standardHeaders: true,
  message: 'Too many requests from this IP...',
  skip: (req) => req.path === '/health'
}));
```
- **File:** `src/server.ts`
- **Vị trí:** Sau Helmet middleware
- **Chức năng:** Giới hạn 500 requests/phút mỗi IP
- **Package:** `express-rate-limit`

---

#### 3. 🔗 **CORS Management** - `server.ts` (dòng 29-51)
```typescript
const allowedOrigins = [
  'http://localhost:8080',
  'http://localhost:5173',
  // ...
];

app.use(cors({ 
  origin: (origin, callback) => {
    if (!origin) return callback(null, true);
    if (allowedOrigins.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  credentials: true 
}));
```
- **File:** `src/server.ts`
- **Vị trí:** Sau Rate Limiting
- **Chức năng:** Whitelist origins được phép truy cập
- **Package:** `cors`

---

#### 4. 📝 **Logging (Morgan)** - `server.ts` (dòng 53)
```typescript
app.use(morgan('combined'));
```
- **File:** `src/server.ts`
- **Vị trí:** Sau CORS middleware
- **Chức năng:** Log mọi HTTP request/response
- **Package:** `morgan`
- **Format:** `combined` (Apache style)

---

#### 5. 🔐 **Authentication (JWT)** - `middleware/auth.ts` (toàn bộ file)
```typescript
export const authenticate = async (req: AuthRequest, res: Response, next: NextFunction) => {
  // 1. Extract token từ header
  const token = req.header('Authorization')?.replace('Bearer ', '');
  
  // 2. Verify JWT signature
  const decoded = jwt.verify(token, SECRET_KEY);
  
  // 3. Verify với User Service
  const r = await axios.get(`${userServiceUrl}/api/users/profile`, { 
    headers: { Authorization: `Bearer ${token}` } 
  });
  
  // 4. Gắn user info vào request
  req.user = { id, username, role };
  next();
};
```
- **File:** `src/middleware/auth.ts`
- **Vị trí:** Middleware riêng biệt
- **Sử dụng:** Import vào routes cần bảo vệ
- **Package:** `jsonwebtoken`, `axios`
- **Cách dùng:**
  ```typescript
  import { authenticate } from './middleware/auth';
  router.post('/api/cart/add', authenticate, handler);
  ```

---

#### 6. 🔀 **Request Routing & Proxy** - `routes/proxyRoutes.ts` (toàn bộ file)

**6.1. Định nghĩa Routing Table (dòng 6-60):**
```typescript
const services = {
  auth: { 
    url: process.env.USER_SERVICE_URL || 'http://localhost:3005', 
    path: '/api/auth' 
  },
  products: { 
    url: process.env.PRODUCT_MANAGER_SERVICE_URL || 'http://localhost:5002', 
    path: '/api/products' 
  },
  cart: { 
    url: process.env.CART_SERVICE_URL || 'http://localhost:3003', 
    path: '/api/cart' 
  },
  // ... 15+ services
};
```

**6.2. Tạo Proxy Middleware (dòng 62-98):**
```typescript
Object.values(services).forEach(service => {
  const proxyOptions = {
    target: service.url,              // URL service đích
    changeOrigin: true,               // Thay đổi origin header
    pathRewrite: { 
      [`^${service.path}`]: service.path 
    },
    timeout: 60000,                   // 60 giây timeout
    
    onProxyReq: (proxyReq, req, res) => {
      // Log request đi
      console.log(`[PROXY REQ] ${req.method} ${req.url} -> ${service.url}`);
      // Forward body
      if (req.body) {
        const bodyData = JSON.stringify(req.body);
        proxyReq.setHeader('Content-Type', 'application/json');
        proxyReq.write(bodyData);
        proxyReq.end();
      }
    },
    
    onProxyRes: (proxyRes, req, res) => {
      // Log response về
      console.log(`[PROXY RES] ${req.url} <- ${proxyRes.statusCode}`);
    },
    
    onError: (err, req, res) => {
      // Handle lỗi
      console.error(`[PROXY ERROR] ${req.url}`, err.message);
      res.status(503).json({ message: 'Service unavailable' });
    }
  };
  
  router.use(service.path, createProxyMiddleware(proxyOptions));
});
```

- **File:** `src/routes/proxyRoutes.ts`
- **Vị trí:** Route handler chính
- **Chức năng:** 
  - Định nghĩa routing table (15+ services)
  - Tạo proxy middleware cho mỗi service
  - Forward requests đến đúng service
  - Handle errors
- **Package:** `http-proxy-middleware`

---

#### 7. ⚖️ **Load Balancing** - Chưa implement

```typescript
// ⚠️ Hiện tại chưa có Load Balancing trong code
// Để implement, cần thêm:

const productServiceInstances = [
  'http://localhost:5002',
  'http://localhost:5003',
  'http://localhost:5004'
];

let currentIndex = 0;

const loadBalancer = (req, res, next) => {
  req.targetService = productServiceInstances[currentIndex];
  currentIndex = (currentIndex + 1) % productServiceInstances.length;
  next();
};

// Hoặc dùng nginx làm load balancer phía trước
```

- **Trạng thái:** Chưa implement trong code hiện tại
- **Lý do:** Mỗi service chỉ có 1 instance
- **Khi nào cần:** Khi scale services lên nhiều instances
- **Giải pháp:**
  - Implement trong code (Round-robin)
  - Dùng Nginx/HAProxy làm Load Balancer
  - Dùng Kubernetes Service Load Balancing

---

### **Workflow Request Flow trong Code:**

```
1. Request đến API Gateway
   ↓
2. server.ts - Trust Proxy (dòng 15)
   app.set('trust proxy', true)
   ↓
3. server.ts - Helmet (dòng 17)
   app.use(helmet())
   ↓
4. server.ts - Rate Limiting (dòng 19-27)
   app.use(rateLimit({ max: 500, windowMs: 60000 }))
   ↓
5. server.ts - CORS (dòng 29-51)
   app.use(cors({ origin: allowedOrigins }))
   ↓
6. server.ts - Logging (dòng 53)
   app.use(morgan('combined'))
   ↓
7. server.ts - Body Parser (dòng 56-72)
   app.use(express.json())
   ↓
8. server.ts - Routes (dòng 102)
   app.use('/', proxyRoutes)
   ↓
9. routes/proxyRoutes.ts - Route Matching
   Match /api/products → Product Manager Service
   ↓
10. routes/proxyRoutes.ts - Proxy Middleware
    createProxyMiddleware({ target, onProxyReq, onProxyRes })
    ↓
11. Forward đến Backend Service
    http://localhost:5002/api/products
    ↓
12. Response trở về qua proxy
    ↓
13. Client nhận response
```

---

### **Environment Variables (.env):**

```bash
# Server
PORT=3000
NODE_ENV=production

# Security
ACCESS_TOKEN_PRIVATE_KEY=your-secret-key

# CORS
FRONTEND_URL=https://smartbuy.com

# Service URLs
USER_SERVICE_URL=http://localhost:3005
USER_MANAGER_SERVICE_URL=http://localhost:3006
PRODUCT_SERVICE_URL=http://localhost:3001
PRODUCT_MANAGER_SERVICE_URL=http://localhost:5002
CART_SERVICE_URL=http://localhost:3003
ORDER_SERVICE_URL=http://localhost:3002
ORDER_MANAGER_SERVICE_URL=http://localhost:5003
PAYMENT_SERVICE_URL=http://localhost:3004
REVIEW_SERVICE_URL=http://localhost:5006
```

---

### **Dependencies (package.json):**

```json
{
  "dependencies": {
    "express": "^4.18.2",              // Web framework
    "helmet": "^7.0.0",                // Security headers
    "express-rate-limit": "^6.10.0",   // Rate limiting
    "cors": "^2.8.5",                  // CORS management
    "morgan": "^1.10.0",               // HTTP logging
    "jsonwebtoken": "^9.0.2",          // JWT authentication
    "http-proxy-middleware": "^2.0.6", // Reverse proxy
    "axios": "^1.5.0",                 // HTTP client
    "dotenv": "^16.3.1"                // Environment variables
  }
}
```

---

### **Tóm tắt vị trí các chức năng:**

| Chức năng | File | Dòng | Package |
|-----------|------|------|---------|
| 🛡️ Security (Helmet) | `server.ts` | 17 | `helmet` |
| 🛡️ Rate Limiting | `server.ts` | 19-27 | `express-rate-limit` |
| 🔗 CORS Management | `server.ts` | 29-51 | `cors` |
| 📝 Logging | `server.ts` | 53 | `morgan` |
| 🔐 Authentication | `middleware/auth.ts` | Toàn bộ | `jsonwebtoken` |
| 🔀 Routing & Proxy | `routes/proxyRoutes.ts` | Toàn bộ | `http-proxy-middleware` |
| ⚖️ Load Balancing | ❌ Chưa có | - | Cần implement |

---

## 🎯 TỔNG QUAN HỆ THỐNG

### Kiến trúc Microservices

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                            │
│  (Vue.js Web App | Mobile App | Third-party Integrations)      │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 │ HTTP/HTTPS Requests
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                       API GATEWAY                               │
│                      (Port 3000)                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  🔐 Authentication (JWT)                                 │  │
│  │     → Xác thực JWT token từ client                      │  │
│  │     → Verify signature và kiểm tra thời hạn             │  │
│  │     → Gắn thông tin user vào request (req.user)         │  │
│  │                                                          │  │
│  │  🛡️ Rate Limiting (500 req/min)                         │  │
│  │     → Giới hạn số request từ 1 IP trong 1 phút         │  │
│  │     → Chống DDoS, brute-force attacks                   │  │
│  │     → Trả về 429 nếu vượt quá giới hạn                  │  │
│  │                                                          │  │
│  │  🔗 CORS Management                                      │  │
│  │     → Kiểm tra origin của request                       │  │
│  │     → Cho phép/từ chối cross-origin requests           │  │
│  │     → Thêm CORS headers vào response                    │  │
│  │                                                          │  │
│  │  🔀 Request Routing                                      │  │
│  │     → Phân tích URL path của request                    │  │
│  │     → Định tuyến đến đúng microservice                  │  │
│  │     → Forward headers và body                           │  │
│  │                                                          │  │
│  │  ⚖️ Load Balancing                                       │  │
│  │     → Phân phối request giữa các service instances     │  │
│  │     → Round-robin hoặc least-connection                 │  │
│  │     → Tăng khả năng chịu tải hệ thống                   │  │
│  │                                                          │  │
│  │  🛡️ Security (Helmet)                                    │  │
│  │     → Thêm HTTP security headers                        │  │
│  │     → Chống XSS, clickjacking, MIME sniffing           │  │
│  │     → Set Content Security Policy                       │  │
│  │                                                          │  │
│  │  📝 Logging (Morgan)                                     │  │
│  │     → Ghi log mọi request/response                      │  │
│  │     → Theo dõi IP, method, path, status code           │  │
│  │     → Audit trail cho security và debugging            │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────┬────────┬────────┬────────┬────────┬────────┬──────────┘
         │        │        │        │        │        │
         ▼        ▼        ▼        ▼        ▼        ▼
┌────────────────────────────────────────────────────────────────┐
│                    MICROSERVICES LAYER                         │
├────────────┬────────────┬────────────┬────────────┬───────────┤
│ User       │ Product    │ Cart       │ Order      │ Payment   │
│ Service    │ Service    │ Service    │ Service    │ Service   │
│ (3005)     │ (3001)     │ (3003)     │ (3002)     │ (3004)    │
├────────────┼────────────┼────────────┼────────────┼───────────┤
│ User Mgr   │ Product    │ Order      │ Review     │ Chatbot   │
│ Service    │ Manager    │ Manager    │ Service    │ Service   │
│ (3006)     │ (5002)     │ (5003)     │ (5006)     │ (5008)    │
└────────────┴────────────┴────────────┴────────────┴───────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DATABASE LAYER                               │
│           MongoDB | MySQL | Redis | Cloud Storage              │
└─────────────────────────────────────────────────────────────────┘
```

---

## � CHI TIẾT CÁC CHỨC NĂNG API GATEWAY

### 1. 🔐 **Authentication (JWT) - Xác Thực Người Dùng**

#### **Định nghĩa:**
Authentication là quá trình xác minh danh tính của người dùng thông qua **JWT (JSON Web Token)** - một chuỗi mã hóa chứa thông tin user.

#### **JWT Token là gì?**
```
JWT Token có 3 phần ngăn cách bởi dấu chấm (.):

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjEyMyIsInVzZXJuYW1lIjoiam9obiJ9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

├─ HEADER (phần 1): Thuật toán mã hóa (HS256, RS256)
├─ PAYLOAD (phần 2): Dữ liệu user (id, username, role, exp)
└─ SIGNATURE (phần 3): Chữ ký số để verify tính toàn vẹn
```

#### **Cơ chế hoạt động:**

```
┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 1: Client gửi request kèm JWT token                   │
└─────────────────────────────────────────────────────────────┘
   Request: GET /api/user/profile
   Headers: {
     Authorization: "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
   }

┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 2: API Gateway extract token từ header                │
└─────────────────────────────────────────────────────────────┘
   const token = req.header('Authorization')?.replace('Bearer ', '');
   
┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 3: Verify JWT signature với SECRET_KEY                │
└─────────────────────────────────────────────────────────────┘
   const decoded = jwt.verify(token, SECRET_KEY);
   
   Kiểm tra:
   ✅ Token có bị modify không? (signature hợp lệ)
   ✅ Token đã hết hạn chưa? (exp < now)
   ✅ Token đúng format không?

┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 4: Verify lại với User Service (Double-check)         │
└─────────────────────────────────────────────────────────────┘
   GET http://userservice:3005/api/users/profile
   Headers: { Authorization: "Bearer <token>" }
   
   Kiểm tra:
   ✅ User còn tồn tại trong DB không?
   ✅ User có bị khóa tài khoản không?
   ✅ Role của user có thay đổi không?

┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 5: Gắn thông tin user vào request                     │
└─────────────────────────────────────────────────────────────┘
   req.user = {
     id: '123',
     username: 'john_doe',
     role: 'customer'
   };
   
   Sau đó forward request đến service đích với user info
```

#### **Thuật ngữ cần hiểu:**

| Thuật ngữ | Giải thích |
|-----------|------------|
| **JWT (JSON Web Token)** | Token dạng JSON được mã hóa, dùng để xác thực user |
| **Bearer Token** | Cách đặt token trong header: `Authorization: Bearer <token>` |
| **Signature** | Chữ ký số để verify token không bị thay đổi |
| **Payload** | Dữ liệu chứa trong token (user id, role, exp time) |
| **exp (expiration)** | Thời gian hết hạn của token (thường 1h - 24h) |
| **Secret Key** | Khóa bí mật dùng để ký và verify token |
| **Access Token** | Token ngắn hạn để truy cập API (1h - 2h) |
| **Refresh Token** | Token dài hạn để lấy access token mới (7-30 ngày) |

#### **Ví dụ thực tế:**
```javascript
// Public endpoint - Không cần auth
GET /api/products → ✅ Không check token

// Protected endpoint - Cần auth
POST /api/cart/add → ❌ Phải có token hợp lệ

// Admin endpoint - Cần auth + role check
DELETE /api/products/123 → ❌ Phải có token + role='admin'
```

---

### 2. 🛡️ **Rate Limiting - Giới Hạn Tốc Độ Truy Cập**

#### **Định nghĩa:**
Rate Limiting là kỹ thuật giới hạn số lượng requests mà một client (IP address) có thể gửi trong một khoảng thời gian nhất định.

#### **Tại sao cần Rate Limiting?**

```
❌ KHÔNG có Rate Limiting:
   Attacker → API Gateway
   ├─ Request 1    ✅
   ├─ Request 2    ✅
   ├─ Request 3    ✅
   ├─ ...
   └─ Request 10000 ✅  ← Server quá tải, crash!

✅ CÓ Rate Limiting (500 req/min):
   Attacker → API Gateway
   ├─ Request 1-500    ✅ OK
   └─ Request 501      ❌ 429 Too Many Requests
```

#### **Cơ chế hoạt động:**

```
┌─────────────────────────────────────────────────────────────┐
│ CÁCH 1: Token Bucket Algorithm (như đổ nước vào xô)        │
└─────────────────────────────────────────────────────────────┘

Mỗi IP có 1 bucket chứa 500 tokens
   
   ┌──────────────┐
   │   Bucket     │  ← 500 tokens
   │  192.168.1.1 │
   └──────────────┘
   
   Request 1 → Lấy 1 token → Còn 499 tokens ✅
   Request 2 → Lấy 1 token → Còn 498 tokens ✅
   ...
   Request 500 → Lấy 1 token → Còn 0 tokens ✅
   Request 501 → Không còn token → ❌ 429 Error
   
   Sau 1 phút → Refill bucket → Lại có 500 tokens

┌─────────────────────────────────────────────────────────────┐
│ CÁCH 2: Sliding Window (cửa sổ trượt)                      │
└─────────────────────────────────────────────────────────────┘

   Đếm requests trong 60 giây gần nhất
   
   10:00:00 - 10:01:00 → 450 requests ✅
   10:00:30 - 10:01:30 → 480 requests ✅
   10:01:00 - 10:02:00 → 520 requests ❌ (vượt 500)
```

#### **Cấu hình trong code:**

```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 60 * 1000,        // 1 phút = 60,000ms
  max: 500,                   // Tối đa 500 requests
  message: 'Too many requests from this IP',
  
  // Đếm dựa trên IP address
  keyGenerator: (req) => {
    return req.ip;  // 192.168.1.1, 203.45.67.89, ...
  },
  
  // Skip rate limit cho một số endpoint
  skip: (req) => {
    return req.path === '/health';  // Health check không bị limit
  },
  
  // Headers response
  standardHeaders: true,  // RateLimit-*
  legacyHeaders: false    // X-RateLimit-*
});

app.use(limiter);
```

#### **Thuật ngữ cần hiểu:**

| Thuật ngữ | Giải thích |
|-----------|------------|
| **Rate Limit** | Giới hạn số requests trong 1 khoảng thời gian |
| **Window** | Khoảng thời gian đếm (VD: 1 phút, 1 giờ) |
| **Quota** | Số requests tối đa trong window (VD: 500, 1000) |
| **DDoS (Distributed Denial of Service)** | Tấn công quá tải server bằng hàng nghìn requests |
| **Brute Force** | Tấn công thử mật khẩu liên tục |
| **IP Address** | Địa chỉ IP của client (dùng để đếm requests) |
| **429 Status Code** | HTTP status "Too Many Requests" |
| **Token Bucket** | Thuật toán rate limiting dùng tokens |
| **Sliding Window** | Thuật toán rate limiting dùng cửa sổ trượt |

#### **Response Headers:**
```
RateLimit-Limit: 500          ← Giới hạn tối đa
RateLimit-Remaining: 234      ← Còn lại bao nhiêu requests
RateLimit-Reset: 1640098800   ← Khi nào reset (Unix timestamp)
```

#### **Ví dụ thực tế:**
```
User A (IP: 192.168.1.1):
  10:00:00 → Request 1-450   ✅ OK
  10:00:45 → Request 451-500 ✅ OK
  10:00:50 → Request 501     ❌ 429 Too Many Requests
  10:01:00 → Request 502     ✅ OK (window đã reset)

Attacker B (IP: 203.45.67.89):
  Gửi 1000 requests/giây
  → Chỉ 500 requests đầu được xử lý
  → 500 requests còn lại bị block
  → Server không bị quá tải ✅
```

---

### 3. 🔗 **CORS Management - Quản Lý Truy Cập Cross-Origin**

#### **Định nghĩa:**
CORS (Cross-Origin Resource Sharing) là cơ chế bảo mật của browser, ngăn chặn các trang web từ domain khác truy cập API của bạn trái phép.

#### **Same-Origin vs Cross-Origin:**

```
┌────────────────────────────────────────────────────────────┐
│ SAME-ORIGIN (Cùng nguồn gốc) - Được phép                 │
└────────────────────────────────────────────────────────────┘

Frontend: https://smartbuy.com/products
API:      https://smartbuy.com/api/products
→ ✅ Cùng protocol (https), cùng domain, cùng port

┌────────────────────────────────────────────────────────────┐
│ CROSS-ORIGIN (Khác nguồn gốc) - Cần CORS                 │
└────────────────────────────────────────────────────────────┘

Frontend: http://localhost:5173              ← Vite dev
API:      http://localhost:3000/api/products ← API Gateway
→ ❌ Khác port (5173 ≠ 3000) → Cần CORS!

Frontend: https://smartbuy.com
API:      https://api.smartbuy.com
→ ❌ Khác subdomain → Cần CORS!
```

#### **Cơ chế hoạt động:**

```
┌─────────────────────────────────────────────────────────────┐
│ SCENARIO: Frontend (localhost:5173) gọi API (localhost:3000)│
└─────────────────────────────────────────────────────────────┘

STEP 1: Browser gửi Preflight Request (OPTIONS)
   ┌──────────────┐
   │   Browser    │ OPTIONS /api/products
   │ :5173        │ Origin: http://localhost:5173
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ API Gateway  │ Check: Origin có trong whitelist không?
   │ :3000        │
   └──────┬───────┘
          │
          ▼ ✅ Có trong whitelist
   Response:
   Access-Control-Allow-Origin: http://localhost:5173
   Access-Control-Allow-Methods: GET, POST, PUT, DELETE
   Access-Control-Allow-Headers: Authorization, Content-Type
   Access-Control-Allow-Credentials: true

STEP 2: Browser gửi Request thực sự
   ┌──────────────┐
   │   Browser    │ GET /api/products
   │ :5173        │ Origin: http://localhost:5173
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ API Gateway  │ Xử lý request + thêm CORS headers
   │ :3000        │
   └──────┬───────┘
          │
          ▼
   Response:
   Access-Control-Allow-Origin: http://localhost:5173
   { "success": true, "products": [...] }
```

#### **Cấu hình CORS:**

```javascript
const cors = require('cors');

// Danh sách origins được phép
const allowedOrigins = [
  'http://localhost:8080',      // Docker Nginx
  'http://localhost:5173',      // Vite dev
  'https://smartbuy.com',       // Production
  'https://admin.smartbuy.com'  // Admin dashboard
];

app.use(cors({
  origin: (origin, callback) => {
    // Cho phép requests không có origin (Postman, mobile apps)
    if (!origin) return callback(null, true);
    
    // Check origin có trong whitelist không
    if (allowedOrigins.includes(origin)) {
      callback(null, true);  // ✅ Cho phép
    } else {
      callback(new Error('Not allowed by CORS'));  // ❌ Chặn
    }
  },
  
  credentials: true,  // Cho phép gửi cookies
  
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
  
  allowedHeaders: ['Content-Type', 'Authorization'],
  
  maxAge: 86400  // Cache preflight response 24 giờ
}));
```

#### **Thuật ngữ cần hiểu:**

| Thuật ngữ | Giải thích |
|-----------|------------|
| **CORS** | Cross-Origin Resource Sharing - Chia sẻ tài nguyên giữa các origins |
| **Origin** | Protocol + Domain + Port (VD: http://localhost:5173) |
| **Same-Origin Policy** | Chính sách bảo mật: chỉ cho phép requests cùng origin |
| **Preflight Request** | Request OPTIONS để check CORS trước khi gửi request thật |
| **Access-Control-Allow-Origin** | Header cho biết origin nào được phép |
| **Whitelist** | Danh sách origins được phép truy cập |
| **Credentials** | Cookies, Authorization headers, TLS client certificates |

#### **CORS Headers:**

```
REQUEST Headers (từ Browser):
  Origin: http://localhost:5173

RESPONSE Headers (từ API Gateway):
  Access-Control-Allow-Origin: http://localhost:5173
  Access-Control-Allow-Methods: GET, POST, PUT, DELETE
  Access-Control-Allow-Headers: Authorization, Content-Type
  Access-Control-Allow-Credentials: true
  Access-Control-Max-Age: 86400
```

#### **Ví dụ thực tế:**

```
✅ ALLOWED:
   Frontend: http://localhost:5173
   API:      http://localhost:3000
   → Origin trong whitelist → OK

❌ BLOCKED:
   Frontend: http://malicious-site.com
   API:      http://localhost:3000
   → Origin KHÔNG trong whitelist → Block!
   
   Browser console:
   "Access to fetch at 'http://localhost:3000/api/products' 
    from origin 'http://malicious-site.com' has been blocked 
    by CORS policy"
```

---

### 4. 🔀 **Request Routing - Định Tuyến Request**

#### **Định nghĩa:**
Request Routing là quá trình phân tích URL path của request và chuyển hướng (proxy) đến đúng microservice backend.

#### **Tại sao cần Routing?**

```
❌ KHÔNG có API Gateway:
   Client phải biết URL của TỪNG service:
   
   http://localhost:3001/api/products    ← Product Service
   http://localhost:3003/api/cart        ← Cart Service
   http://localhost:3005/api/auth        ← User Service
   http://localhost:5002/api/orders      ← Order Service
   
   → Client phải quản lý 10+ URLs
   → Khó bảo trì khi service thay đổi URL/port

✅ CÓ API Gateway:
   Client chỉ cần biết 1 URL:
   
   http://localhost:3000/api/products    → Route tới Product Service
   http://localhost:3000/api/cart        → Route tới Cart Service
   http://localhost:3000/api/auth        → Route tới User Service
   http://localhost:3000/api/orders      → Route tới Order Service
   
   → Single entry point
   → Dễ bảo trì
```

#### **Cơ chế hoạt động:**

```
┌─────────────────────────────────────────────────────────────┐
│ STEP 1: Client gửi request đến API Gateway                 │
└─────────────────────────────────────────────────────────────┘
   GET http://localhost:3000/api/products?category=laptop

┌─────────────────────────────────────────────────────────────┐
│ STEP 2: API Gateway parse URL path                         │
└─────────────────────────────────────────────────────────────┘
   Path: /api/products
   Query: ?category=laptop
   Method: GET

┌─────────────────────────────────────────────────────────────┐
│ STEP 3: Match path với routing table                       │
└─────────────────────────────────────────────────────────────┘
   Routing Table:
   ┌────────────────────┬──────────────────────────┐
   │ Path Pattern       │ Target Service           │
   ├────────────────────┼──────────────────────────┤
   │ /api/products/*    │ http://localhost:5002    │
   │ /api/cart/*        │ http://localhost:3003    │
   │ /api/auth/*        │ http://localhost:3005    │
   │ /api/orders/*      │ http://localhost:5003    │
   └────────────────────┴──────────────────────────┘
   
   Match: /api/products/* → Product Manager Service

┌─────────────────────────────────────────────────────────────┐
│ STEP 4: Rewrite path (nếu cần) và forward request          │
└─────────────────────────────────────────────────────────────┘
   Original: /api/products?category=laptop
   Target:   http://localhost:5002/api/products?category=laptop
   
   Forward với:
   ✅ Same path
   ✅ Same query params
   ✅ Same headers (Authorization, Content-Type, ...)
   ✅ Same body (nếu POST/PUT)

┌─────────────────────────────────────────────────────────────┐
│ STEP 5: Nhận response từ service và forward về client      │
└─────────────────────────────────────────────────────────────┘
   Product Manager Service → API Gateway → Client
   { "success": true, "products": [...] }
```

#### **Routing Configuration:**

```javascript
const services = {
  products: {
    url: 'http://localhost:5002',
    path: '/api/products'
  },
  cart: {
    url: 'http://localhost:3003',
    path: '/api/cart'
  },
  auth: {
    url: 'http://localhost:3005',
    path: '/api/auth'
  }
};

// Tạo proxy middleware cho mỗi service
Object.values(services).forEach(service => {
  router.use(
    service.path,
    createProxyMiddleware({
      target: service.url,
      changeOrigin: true,
      pathRewrite: {
        [`^${service.path}`]: service.path
      }
    })
  );
});
```

#### **Thuật ngữ cần hiểu:**

| Thuật ngữ | Giải thích |
|-----------|------------|
| **Routing** | Định tuyến - quyết định request đi đến service nào |
| **Path** | Đường dẫn URL (VD: /api/products) |
| **Proxy** | Trung gian chuyển tiếp request từ client → service |
| **Reverse Proxy** | Proxy ngược - client không biết địa chỉ thật của service |
| **Path Rewriting** | Viết lại đường dẫn khi forward (VD: /v1/products → /api/products) |
| **Upstream** | Service đích nhận request |
| **Downstream** | Client gửi request |
| **Service Discovery** | Tự động tìm địa chỉ của services |

#### **Path Matching Strategies:**

```javascript
// 1. Exact Match (khớp chính xác)
/api/products → ONLY /api/products

// 2. Prefix Match (khớp tiền tố)
/api/products/* → /api/products, /api/products/123, /api/products/search

// 3. Regex Match (khớp pattern)
/api/products/[0-9]+ → /api/products/123, /api/products/456

// 4. Wildcard (khớp tất cả)
/api/* → Mọi path bắt đầu bằng /api/
```

#### **Ví dụ thực tế:**

```
REQUEST 1:
  Client: GET http://localhost:3000/api/products/123
  → Route to: http://localhost:5002/api/products/123
  → Product Manager Service

REQUEST 2:
  Client: POST http://localhost:3000/api/cart/add
  → Route to: http://localhost:3003/api/cart/add
  → Cart Service

REQUEST 3:
  Client: GET http://localhost:3000/api/orders/history
  → Route to: http://localhost:5003/api/orders/history
  → Order Manager Service
```

---

### 5. ⚖️ **Load Balancing - Cân Bằng Tải**

#### **Định nghĩa:**
Load Balancing là kỹ thuật phân phối requests đồng đều giữa nhiều instances (bản sao) của cùng một service để tăng khả năng chịu tải và tính sẵn sàng.

#### **Tại sao cần Load Balancing?**

```
❌ KHÔNG có Load Balancing:
   
   1000 requests/giây → Product Service (Instance 1)
                        ↓
                     ⚠️ Quá tải
                     ⚠️ Chậm
                     ⚠️ Có thể crash

✅ CÓ Load Balancing:

   1000 requests/giây → Load Balancer
                        ├─ 333 req → Product Service (Instance 1) ✅
                        ├─ 333 req → Product Service (Instance 2) ✅
                        └─ 334 req → Product Service (Instance 3) ✅
                        
   → Mỗi instance chỉ xử lý ~333 req/s
   → Không quá tải
   → Nếu 1 instance chết, 2 instance còn lại vẫn hoạt động
```

#### **Load Balancing Algorithms:**

```
┌─────────────────────────────────────────────────────────────┐
│ 1. ROUND-ROBIN (Vòng tròn)                                 │
└─────────────────────────────────────────────────────────────┘

Request 1 → Instance 1
Request 2 → Instance 2
Request 3 → Instance 3
Request 4 → Instance 1  ← Quay lại từ đầu
Request 5 → Instance 2
...

Ưu điểm: Đơn giản, phân phối đều
Nhược điểm: Không quan tâm đến tải hiện tại của instance

┌─────────────────────────────────────────────────────────────┐
│ 2. LEAST CONNECTIONS (Ít kết nối nhất)                     │
└─────────────────────────────────────────────────────────────┘

Instance 1: 10 connections
Instance 2: 5 connections  ← Chọn cái này (ít nhất)
Instance 3: 8 connections

Request mới → Instance 2

Ưu điểm: Cân bằng tải thực sự
Nhược điểm: Phức tạp hơn, cần track connections

┌─────────────────────────────────────────────────────────────┐
│ 3. WEIGHTED (Trọng số)                                     │
└─────────────────────────────────────────────────────────────┘

Instance 1: Weight 3 (server mạnh) → 60% requests
Instance 2: Weight 1 (server yếu)  → 20% requests
Instance 3: Weight 1 (server yếu)  → 20% requests

Ưu điểm: Linh hoạt theo cấu hình server
Nhược điểm: Cần config trọng số thủ công

┌─────────────────────────────────────────────────────────────┐
│ 4. IP HASH (Hash theo IP)                                  │
└─────────────────────────────────────────────────────────────┘

hash(192.168.1.1) % 3 = 1 → Instance 1
hash(203.45.67.89) % 3 = 2 → Instance 2
hash(10.0.0.5) % 3 = 0    → Instance 3

Cùng IP → Cùng instance (sticky session)

Ưu điểm: Session persistence
Nhược điểm: Phân phối không đều nếu ít clients
```

#### **Cơ chế hoạt động:**

```
┌─────────────────────────────────────────────────────────────┐
│ Setup: 3 Product Service instances                         │
└─────────────────────────────────────────────────────────────┘

docker-compose.yml:
  product-service-1:
    image: product-service
    ports: ["5002:5002"]
  
  product-service-2:
    image: product-service
    ports: ["5003:5002"]
  
  product-service-3:
    image: product-service
    ports: ["5004:5002"]

┌─────────────────────────────────────────────────────────────┐
│ API Gateway configuration                                   │
└─────────────────────────────────────────────────────────────┘

const targets = [
  'http://localhost:5002',
  'http://localhost:5003',
  'http://localhost:5004'
];

let currentIndex = 0;

const loadBalancer = (req, res, next) => {
  // Round-robin
  const target = targets[currentIndex];
  currentIndex = (currentIndex + 1) % targets.length;
  
  req.targetService = target;
  next();
};
```

#### **Health Checks:**

```javascript
// Ping services để check còn sống không
const healthCheck = setInterval(async () => {
  for (const target of targets) {
    try {
      await axios.get(`${target}/health`, { timeout: 2000 });
      console.log(`✅ ${target} is healthy`);
    } catch (err) {
      console.log(`❌ ${target} is down`);
      // Loại bỏ khỏi pool
      targets = targets.filter(t => t !== target);
    }
  }
}, 30000);  // Check mỗi 30 giây
```

#### **Thuật ngữ cần hiểu:**

| Thuật ngữ | Giải thích |
|-----------|------------|
| **Load Balancer** | Bộ cân bằng tải - phân phối requests |
| **Instance** | Một bản sao của service đang chạy |
| **Round-Robin** | Thuật toán vòng tròn |
| **Least Connections** | Chọn instance có ít connections nhất |
| **Weighted** | Phân phối theo trọng số |
| **Health Check** | Kiểm tra service còn hoạt động không |
| **Failover** | Chuyển sang instance khác khi 1 instance chết |
| **High Availability** | Tính sẵn sàng cao - luôn có service hoạt động |
| **Sticky Session** | Request từ cùng client → cùng instance |

#### **Ví dụ thực tế:**

```
SCENARIO: 9 requests đến trong 3 giây

Time  Request  →  Instance (Round-Robin)
────────────────────────────────────────
0.0s  Req 1   →  Instance 1
0.3s  Req 2   →  Instance 2
0.6s  Req 3   →  Instance 3
0.9s  Req 4   →  Instance 1
1.2s  Req 5   →  Instance 2
1.5s  Req 6   →  Instance 3
1.8s  Req 7   →  Instance 1
2.1s  Req 8   →  Instance 2
2.4s  Req 9   →  Instance 3

Result:
  Instance 1: xử lý 3 requests (33%)
  Instance 2: xử lý 3 requests (33%)
  Instance 3: xử lý 3 requests (33%)
  
→ Phân phối đồng đều ✅
```

---

### 6. 🛡️ **Security (Helmet) - Bảo Mật HTTP Headers**

#### **Định nghĩa:**
Helmet là middleware Express.js tự động thêm các HTTP security headers để bảo vệ ứng dụng khỏi các lỗ hổng bảo mật web phổ biến.

#### **Các Headers Helmet thêm vào:**

```javascript
app.use(helmet());

// Tương đương với:
app.use(helmet.contentSecurityPolicy());
app.use(helmet.crossOriginEmbedderPolicy());
app.use(helmet.crossOriginOpenerPolicy());
app.use(helmet.crossOriginResourcePolicy());
app.use(helmet.dnsPrefetchControl());
app.use(helmet.frameguard());
app.use(helmet.hidePoweredBy());
app.use(helmet.hsts());
app.use(helmet.ieNoOpen());
app.use(helmet.noSniff());
app.use(helmet.originAgentCluster());
app.use(helmet.permittedCrossDomainPolicies());
app.use(helmet.referrerPolicy());
app.use(helmet.xssFilter());
```

#### **Chi tiết từng Header:**

```
┌─────────────────────────────────────────────────────────────┐
│ 1. X-Content-Type-Options: nosniff                         │
└─────────────────────────────────────────────────────────────┘

Chặn: MIME Sniffing attack
Cách hoạt động: Browser không được đoán content-type

❌ VD tấn công:
   Upload file: malicious.txt (thực ra là script)
   Browser đoán: "Ồ, có vẻ là HTML" → Execute script
   
✅ Với header này:
   Browser: "Content-Type: text/plain" → Chỉ hiển thị text
   → Không execute script

┌─────────────────────────────────────────────────────────────┐
│ 2. X-Frame-Options: DENY                                   │
└─────────────────────────────────────────────────────────────┘

Chặn: Clickjacking attack
Cách hoạt động: Ngăn trang của bạn bị embed trong iframe

❌ VD tấn công:
   <iframe src="https://smartbuy.com/payment">
   → Attacker lừa user click vào nút ẩn trong iframe
   
✅ Với header này:
   Browser chặn: "Cannot display in iframe"
   
Options:
   - DENY: Không cho phép iframe
   - SAMEORIGIN: Chỉ cho phép iframe từ cùng domain

┌─────────────────────────────────────────────────────────────┐
│ 3. X-XSS-Protection: 1; mode=block                         │
└─────────────────────────────────────────────────────────────┘

Chặn: Cross-Site Scripting (XSS)
Cách hoạt động: Browser tự động block XSS attacks

❌ VD tấn công:
   URL: /search?q=<script>alert('XSS')</script>
   → Script được execute
   
✅ Với header này:
   Browser detect script trong URL → Block page

┌─────────────────────────────────────────────────────────────┐
│ 4. Strict-Transport-Security: max-age=15552000             │
└─────────────────────────────────────────────────────────────┘

Chặn: Man-in-the-Middle attack
Cách hoạt động: Force HTTPS cho mọi requests

❌ Không có HSTS:
   http://smartbuy.com → Attacker intercept → Steal data
   
✅ Có HSTS:
   Browser tự động: http:// → https://
   → Luôn dùng encrypted connection
   
max-age=15552000 = 180 ngày

┌─────────────────────────────────────────────────────────────┐
│ 5. Content-Security-Policy (CSP)                           │
└─────────────────────────────────────────────────────────────┘

Chặn: XSS, data injection attacks
Cách hoạt động: Whitelist các nguồn được phép load

❌ Không có CSP:
   <script src="http://malicious.com/evil.js"></script>
   → Script được load và execute
   
✅ Có CSP:
   Content-Security-Policy: script-src 'self' https://cdn.com
   → Chỉ cho phép scripts từ same domain hoặc cdn.com
   
Example policy:
   default-src 'self';
   script-src 'self' https://cdn.jsdelivr.net;
   style-src 'self' 'unsafe-inline';
   img-src 'self' data: https:;
```

#### **Cấu hình Helmet:**

```javascript
const helmet = require('helmet');

// Basic usage
app.use(helmet());

// Custom configuration
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "https://cdn.jsdelivr.net"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", "data:", "https:"],
      connectSrc: ["'self'", "https://api.smartbuy.com"],
      fontSrc: ["'self'", "https://fonts.gstatic.com"],
      objectSrc: ["'none'"],
      upgradeInsecureRequests: []
    }
  },
  hsts: {
    maxAge: 31536000,  // 1 năm
    includeSubDomains: true,
    preload: true
  }
}));
```

#### **Thuật ngữ cần hiểu:**

| Thuật ngữ | Giải thích |
|-----------|------------|
| **XSS** | Cross-Site Scripting - inject malicious scripts |
| **Clickjacking** | Lừa user click vào element ẩn trong iframe |
| **MIME Sniffing** | Browser đoán content-type → execute malicious file |
| **CSP** | Content Security Policy - whitelist nguồn resources |
| **HSTS** | HTTP Strict Transport Security - force HTTPS |
| **Man-in-the-Middle** | Attacker nghe lén/thay đổi traffic giữa client-server |
| **iframe** | HTML element để embed trang khác |
| **Referrer** | Header chứa URL của trang trước đó |

#### **Response Headers Example:**

```
Request: GET /api/products
Response Headers:

Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.jsdelivr.net
Cross-Origin-Embedder-Policy: require-corp
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Resource-Policy: same-origin
X-Content-Type-Options: nosniff
X-DNS-Prefetch-Control: off
X-Download-Options: noopen
X-Frame-Options: SAMEORIGIN
X-Permitted-Cross-Domain-Policies: none
X-XSS-Protection: 0
Strict-Transport-Security: max-age=15552000; includeSubDomains
```

---

### 7. 📝 **Logging (Morgan) - Ghi Nhận Logs**

#### **Định nghĩa:**
Logging là quá trình ghi lại thông tin về mọi request/response để theo dõi, debug, audit, và phân tích hành vi hệ thống.

#### **Tại sao cần Logging?**

```
✅ Security Audit:
   Ai đã truy cập endpoint nào?
   Có IP nào đáng ngờ không?
   
✅ Debugging:
   Request nào bị lỗi 500?
   Thời gian xử lý request bao lâu?
   
✅ Performance Monitoring:
   Endpoint nào chậm nhất?
   Traffic cao vào giờ nào?
   
✅ Business Analytics:
   Sản phẩm nào được xem nhiều nhất?
   User từ quốc gia nào?
```

#### **Morgan Log Formats:**

```javascript
const morgan = require('morgan');

┌─────────────────────────────────────────────────────────────┐
│ 1. COMBINED FORMAT (Apache style)                          │
└─────────────────────────────────────────────────────────────┘

app.use(morgan('combined'));

Output:
192.168.1.1 - john_doe [21/Dec/2025:10:30:45 +0000] 
"GET /api/products HTTP/1.1" 200 2435 
"http://localhost:5173/products" 
"Mozilla/5.0 (Windows NT 10.0; Win64; x64)..."

Format:
:remote-addr - :remote-user [:date] 
":method :url HTTP/:http-version" :status :res[content-length] 
":referrer" ":user-agent"

┌─────────────────────────────────────────────────────────────┐
│ 2. COMMON FORMAT                                            │
└─────────────────────────────────────────────────────────────┘

app.use(morgan('common'));

Output:
192.168.1.1 - john_doe [21/Dec/2025:10:30:45 +0000] 
"GET /api/products HTTP/1.1" 200 2435

┌─────────────────────────────────────────────────────────────┐
│ 3. DEV FORMAT (Development)                                │
└─────────────────────────────────────────────────────────────┘

app.use(morgan('dev'));

Output:
GET /api/products 200 45.123 ms - 2435
         ↑         ↑    ↑          ↑
       method   status time    response size

Có màu sắc:
  Green:  2xx (success)
  Yellow: 3xx (redirect)
  Red:    4xx/5xx (error)

┌─────────────────────────────────────────────────────────────┐
│ 4. TINY FORMAT (Minimal)                                   │
└─────────────────────────────────────────────────────────────┘

app.use(morgan('tiny'));

Output:
GET /api/products 200 2435 - 45.123 ms

┌─────────────────────────────────────────────────────────────┐
│ 5. CUSTOM FORMAT                                            │
└─────────────────────────────────────────────────────────────┘

morgan.token('user-id', (req) => req.user?.id || 'anonymous');

app.use(morgan(':method :url :status :res[content-length] - ' +
               ':response-time ms [User: :user-id]'));

Output:
GET /api/cart/add 200 512 - 23.456 ms [User: 123]
```

#### **Morgan Tokens (Variables):**

| Token | Giải thích | Ví dụ |
|-------|------------|-------|
| `:method` | HTTP method | GET, POST, PUT |
| `:url` | URL path + query | /api/products?page=1 |
| `:status` | HTTP status code | 200, 404, 500 |
| `:res[content-length]` | Response size (bytes) | 2435 |
| `:response-time` | Time to process (ms) | 45.123 |
| `:remote-addr` | Client IP | 192.168.1.1 |
| `:remote-user` | Authenticated user | john_doe |
| `:date` | Date/time | 21/Dec/2025:10:30:45 |
| `:http-version` | HTTP version | 1.1, 2.0 |
| `:referrer` | Referrer URL | http://localhost:5173 |
| `:user-agent` | Browser/client info | Mozilla/5.0... |

#### **Log to File:**

```javascript
const morgan = require('morgan');
const fs = require('fs');
const path = require('path');

// Create write stream
const accessLogStream = fs.createWriteStream(
  path.join(__dirname, 'logs', 'access.log'),
  { flags: 'a' }  // append
);

// Log to file
app.use(morgan('combined', { stream: accessLogStream }));

// Also log to console
app.use(morgan('dev'));
```

#### **Custom Logging với Winston:**

```javascript
const winston = require('winston');
const morgan = require('morgan');

// Winston logger
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ 
      filename: 'logs/error.log', 
      level: 'error' 
    }),
    new winston.transports.File({ 
      filename: 'logs/combined.log' 
    })
  ]
});

// Morgan stream to Winston
const stream = {
  write: (message) => logger.info(message.trim())
};

app.use(morgan('combined', { stream }));

// Custom request logging
app.use((req, res, next) => {
  logger.info({
    timestamp: new Date().toISOString(),
    method: req.method,
    url: req.url,
    ip: req.ip,
    userId: req.user?.id,
    userAgent: req.get('user-agent')
  });
  next();
});
```

#### **Thuật ngữ cần hiểu:**

| Thuật ngữ | Giải thích |
|-----------|------------|
| **Logging** | Ghi lại thông tin về events, requests, errors |
| **Log Level** | Mức độ quan trọng (debug, info, warn, error) |
| **Access Log** | Log về requests (who, what, when, how) |
| **Error Log** | Log về errors và exceptions |
| **Audit Trail** | Lịch sử đầy đủ các hành động để audit |
| **Log Rotation** | Tự động chia nhỏ log files theo ngày/size |
| **Centralized Logging** | Tập trung logs từ nhiều services (ELK, CloudWatch) |
| **Log Aggregation** | Thu thập và phân tích logs từ nhiều nguồn |

#### **Log Analysis Example:**

```bash
# Đếm requests theo status code
cat access.log | awk '{print $9}' | sort | uniq -c
  450 200
   45 404
   12 500
    3 401

# Top 10 IPs có nhiều requests nhất
cat access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head -10

# Requests chậm nhất (>1s)
cat access.log | awk '$NF > 1000 {print $0}'

# Tìm errors (5xx)
grep " 5[0-9][0-9] " access.log
```

#### **Ví dụ thực tế - Logs trong 1 ngày:**

```
[2025-12-21T08:00:15.123Z] GET /api/products 200 23ms - 192.168.1.5
[2025-12-21T08:00:16.456Z] POST /api/auth/login 200 156ms - 192.168.1.10
[2025-12-21T08:00:17.789Z] GET /api/cart 401 5ms - 192.168.1.15
                                            ↑
                                      Unauthorized!

[2025-12-21T08:05:23.123Z] POST /api/products 500 1234ms - 192.168.1.20
                                               ↑       ↑
                                           Error!   Slow!

Phân tích:
  - Có 1 request unauthorized → Check security
  - Có 1 request error 500 → Check logs service
  - Request POST /api/products mất 1.2s → Optimize!
```

---

## �🔧 CƠ CHẾ HOẠT ĐỘNG CHI TIẾT

### 1. **Request Flow (Luồng xử lý request)**

```
┌─────────┐
│ Client  │
└────┬────┘
     │ 1. HTTP Request
     │    GET /api/products?category=laptop
     │    Headers: Authorization: Bearer <JWT_TOKEN>
     ▼
┌──────────────────────────────────────────┐
│         API GATEWAY (Port 3000)          │
│                                          │
│  STEP 1: Security Middleware             │
│  ├─ Helmet: Set security headers        │
│  └─ Rate Limit: Check 500 req/min       │
│                                          │
│  STEP 2: CORS Validation                │
│  └─ Check allowed origins               │
│                                          │
│  STEP 3: Request Parsing                │
│  ├─ JSON body parser (limit: 50mb)     │
│  └─ URL-encoded parser                  │
│                                          │
│  STEP 4: Logging                        │
│  └─ Morgan: Log request details         │
│                                          │
│  STEP 5: Route Matching                 │
│  └─ Match /api/products → Product Mgr   │
│                                          │
│  STEP 6: Authentication (Optional)      │
│  ├─ Extract JWT from header             │
│  ├─ Verify token signature              │
│  ├─ Verify with User Service            │
│  └─ Attach user info to request         │
│                                          │
│  STEP 7: Proxy Request                  │
│  ├─ Target: http://localhost:5002      │
│  ├─ Path rewrite                        │
│  ├─ Forward headers                     │
│  └─ Send request                        │
└────┬─────────────────────────────────────┘
     │ 2. Proxied Request
     │    GET /api/products?category=laptop
     │    Headers: All original headers
     ▼
┌──────────────────────────────────────────┐
│   Product Manager Service (Port 5002)    │
│                                          │
│  ├─ Process business logic              │
│  ├─ Query database                      │
│  └─ Return response                     │
└────┬─────────────────────────────────────┘
     │ 3. Service Response
     │    200 OK
     │    { success: true, products: [...] }
     ▼
┌──────────────────────────────────────────┐
│         API GATEWAY (Port 3000)          │
│                                          │
│  STEP 8: Response Handling              │
│  ├─ Log response status                 │
│  ├─ Add CORS headers                    │
│  └─ Forward to client                   │
└────┬─────────────────────────────────────┘
     │ 4. Final Response
     │    200 OK
     │    { success: true, products: [...] }
     ▼
┌─────────┐
│ Client  │
└─────────┘
```

---

## 📡 ROUTING TABLE - Service Mapping

API Gateway định tuyến requests đến các microservices dựa trên **path prefix**:

| **Client Endpoint**              | **Target Service**           | **Port** | **Mô tả**                          |
|----------------------------------|------------------------------|----------|------------------------------------|
| `/api/auth/*`                    | User Service                 | 3005     | Đăng ký, đăng nhập, JWT            |
| `/api/user/addresses/*`          | User Service                 | 3005     | Địa chỉ giao hàng của user         |
| `/api/user/wishlist/*`           | User Service                 | 3005     | Danh sách yêu thích                |
| `/api/users/*`                   | User Manager Service         | 3006     | Admin quản lý users                |
| `/api/addresses/*`               | User Manager Service         | 3006     | Admin quản lý tất cả addresses     |
| `/api/product/*`                 | Product Service              | 3001     | Xem sản phẩm (legacy)              |
| `/api/products/*`                | Product Manager Service      | 5002     | CRUD sản phẩm (Admin)              |
| `/api/categories/*`              | Product Manager Service      | 5002     | CRUD danh mục                      |
| `/api/brands/*`                  | Product Manager Service      | 5002     | CRUD thương hiệu                   |
| `/api/colors/*`                  | Product Manager Service      | 5002     | CRUD màu sắc                       |
| `/api/memories/*`                | Product Manager Service      | 5002     | CRUD dung lượng                    |
| `/api/specifications/*`          | Product Manager Service      | 5002     | CRUD thông số kỹ thuật             |
| `/api/cart/*`                    | Cart Service                 | 3003     | Giỏ hàng                           |
| `/api/order/*`                   | Order Service                | 3002     | Đặt hàng (User)                    |
| `/api/orders/*`                  | Order Manager Service        | 5003     | Quản lý đơn hàng (Admin)           |
| `/api/payments/*`                | Payment Service              | 3004     | VNPay, Momo, thanh toán            |
| `/api/reviews/*`                 | Review Service               | 5006     | Đánh giá sản phẩm                  |
| `/uploads/*`                     | Product Manager Service      | 5002     | Static files (images)              |

---

## 🔐 AUTHENTICATION MECHANISM

### JWT-based Authentication

```javascript
// Flow xác thực JWT

1. Client gửi request với JWT token
   ┌─────────────────────────────────────────┐
   │ GET /api/orders/123                     │
   │ Headers:                                │
   │   Authorization: Bearer eyJhbGc...      │
   └─────────────────────────────────────────┘

2. API Gateway extract token
   ┌─────────────────────────────────────────┐
   │ const token = req.header('Authorization')
   │              .replace('Bearer ', '');   │
   └─────────────────────────────────────────┘

3. Verify JWT signature
   ┌─────────────────────────────────────────┐
   │ const decoded = jwt.verify(token,       │
   │   process.env.ACCESS_TOKEN_PRIVATE_KEY) │
   │                                         │
   │ decoded = {                             │
   │   id: '123',                            │
   │   username: 'john_doe',                 │
   │   role: 'customer'                      │
   │ }                                       │
   └─────────────────────────────────────────┘

4. Verify với User Service
   ┌─────────────────────────────────────────┐
   │ GET http://localhost:3005/api/users/profile │
   │ Headers: Authorization: Bearer <token>  │
   │                                         │
   │ Response: { success: true, user: {...} }│
   └─────────────────────────────────────────┘

5. Attach user info vào request
   ┌─────────────────────────────────────────┐
   │ req.user = {                            │
   │   id: '123',                            │
   │   username: 'john_doe',                 │
   │   role: 'customer'                      │
   │ }                                       │
   │ next(); // Tiếp tục đến service         │
   └─────────────────────────────────────────┘

6. Proxy request tới target service
   ┌─────────────────────────────────────────┐
   │ Headers được forward kèm user info      │
   │ Target service nhận được authenticated  │
   │ request và xử lý business logic         │
   └─────────────────────────────────────────┘
```

### Protected vs Public Routes

```typescript
// Public routes (không cần authentication)
- GET  /health
- GET  /api/info
- POST /api/auth/login
- POST /api/auth/register
- GET  /api/products  (xem sản phẩm)
- GET  /api/product/:id

// Protected routes (cần JWT token)
- GET  /api/user/addresses
- POST /api/cart/add
- POST /api/order/create
- GET  /api/orders  (Admin only)
- POST /api/products (Admin only)
```

---

## 🛡️ SECURITY FEATURES

### 1. **Helmet - HTTP Security Headers**

```javascript
app.use(helmet());

// Helmet tự động thêm security headers:
// - X-Content-Type-Options: nosniff
// - X-Frame-Options: DENY
// - X-XSS-Protection: 1; mode=block
// - Strict-Transport-Security: max-age=15552000
```

### 2. **Rate Limiting - DDoS Protection**

```javascript
app.use(rateLimit({ 
  windowMs: 60 * 1000,  // 1 phút
  max: 500,             // Tối đa 500 requests
  message: 'Too many requests, please try again after a minute',
  skip: (req) => req.path === '/health' // Skip health check
}));

// Giới hạn:
// - 500 requests/phút = ~8 requests/giây
// - Đủ cho Admin Dashboard (~20-25 requests khi load)
// - Chống brute-force, DDoS attacks
```

### 3. **CORS - Cross-Origin Security**

```javascript
const allowedOrigins = [
  'http://localhost:8080',   // Docker production
  'http://localhost:5173',   // Vite dev server
  'http://localhost',        // Direct access
  process.env.FRONTEND_URL   // Environment variable
];

app.use(cors({ 
  origin: (origin, callback) => {
    // Allow requests with no origin (Postman, mobile apps)
    if (!origin) return callback(null, true);
    
    if (allowedOrigins.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  credentials: true  // Allow cookies
}));
```

### 4. **Request Size Limiting**

```javascript
// Giới hạn body size để chống memory overflow
app.use(express.json({ limit: '50mb' }));
app.use(express.urlencoded({ 
  extended: true, 
  limit: '50mb' 
}));

// Cho phép upload ảnh lớn nhưng vẫn an toàn
```

---

## 📊 LOGGING & MONITORING

### Morgan Logging

```javascript
app.use(morgan('combined'));

// Log format:
// :remote-addr - :remote-user [:date] ":method :url HTTP/:http-version" 
// :status :res[content-length] ":referrer" ":user-agent"

// Example:
// 127.0.0.1 - - [21/Dec/2025:10:30:45 +0000] 
// "GET /api/products HTTP/1.1" 200 1234 
// "http://localhost:5173" "Mozilla/5.0..."
```

### Custom Request Logging

```javascript
app.use((req, res, next) => {
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.path}`);
  next();
});

// Output:
// [2025-12-21T10:30:45.123Z] GET /api/products
// [2025-12-21T10:30:45.456Z] POST /api/cart/add
```

### Proxy Logging

```javascript
onProxyReq: (proxyReq, req, res) => {
  console.log(`[PROXY REQ] ${req.method} ${req.url} -> ${service.url}${req.url}`);
},
onProxyRes: (proxyRes, req, res) => {
  console.log(`[PROXY RES] ${req.method} ${req.url} <- ${proxyRes.statusCode}`);
},
onError: (err, req, res) => {
  console.error(`[PROXY ERROR] ${req.method} ${req.url} ->`, err.message);
}

// Output:
// [PROXY REQ] GET /api/products -> http://localhost:5002/api/products
// [PROXY RES] GET /api/products <- 200
```

---

## 🔀 REVERSE PROXY MECHANISM

### http-proxy-middleware

```javascript
const proxyOptions = {
  target: service.url,              // Target service URL
  changeOrigin: true,               // Thay đổi origin header
  pathRewrite: {                    // Rewrite path nếu cần
    [`^${service.path}`]: service.path 
  },
  timeout: 60000,                   // 60 giây timeout
  proxyTimeout: 60000,              // Proxy timeout
  
  onProxyReq: (proxyReq, req, res) => {
    // Forward request body
    if (req.body) {
      const bodyData = JSON.stringify(req.body);
      proxyReq.setHeader('Content-Type', 'application/json');
      proxyReq.setHeader('Content-Length', Buffer.byteLength(bodyData));
      proxyReq.write(bodyData);
      proxyReq.end();
    }
  },
  
  onProxyRes: (proxyRes, req, res) => {
    // Log response
    console.log(`Response: ${proxyRes.statusCode}`);
  },
  
  onError: (err, req, res) => {
    // Handle errors
    if (!res.headersSent) {
      res.status(503).json({ 
        success: false, 
        message: 'Service unavailable' 
      });
    }
  }
};

router.use(service.path, createProxyMiddleware(proxyOptions));
```

---

## 🚀 DEPLOYMENT & CONFIGURATION

### Environment Variables

```env
# Server
PORT=3000
NODE_ENV=production

# Security
ACCESS_TOKEN_PRIVATE_KEY=your-secret-key-here

# CORS
FRONTEND_URL=https://smartbuy.com

# Service URLs
USER_SERVICE_URL=http://localhost:3005
USER_MANAGER_SERVICE_URL=http://localhost:3006
PRODUCT_SERVICE_URL=http://localhost:3001
PRODUCT_MANAGER_SERVICE_URL=http://localhost:5002
CART_SERVICE_URL=http://localhost:3003
ORDER_SERVICE_URL=http://localhost:3002
ORDER_MANAGER_SERVICE_URL=http://localhost:5003
PAYMENT_SERVICE_URL=http://localhost:3004
REVIEW_SERVICE_URL=http://localhost:5006
CHATBOT_SERVICE_URL=http://localhost:5008
```

### Docker Deployment

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci --only=production

# Copy source
COPY . .

# Build TypeScript
RUN npm run build

# Expose port
EXPOSE 3000

# Start
CMD ["npm", "start"]
```

### Docker Compose Integration

```yaml
version: '3.8'

services:
  api-gateway:
    build: ./server/api-gateway
    ports:
      - "3000:3000"
    environment:
      - PORT=3000
      - USER_SERVICE_URL=http://userservice:3005
      - PRODUCT_SERVICE_URL=http://productservice:3001
      - CART_SERVICE_URL=http://cartservice:3003
      - ORDER_SERVICE_URL=http://orderservice:3002
      - PAYMENT_SERVICE_URL=http://paymentservice:3004
    depends_on:
      - userservice
      - productservice
      - cartservice
      - orderservice
      - paymentservice
    networks:
      - smartbuy-network

networks:
  smartbuy-network:
    driver: bridge
```

---

## 📈 PERFORMANCE & SCALABILITY

### 1. **Load Balancing**

```
                    ┌─────────────────┐
                    │  API Gateway    │
                    │   (Port 3000)   │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ Product Service │ │ Product Service │ │ Product Service │
│  Instance 1     │ │  Instance 2     │ │  Instance 3     │
│  (Port 5002)    │ │  (Port 5003)    │ │  (Port 5004)    │
└─────────────────┘ └─────────────────┘ └─────────────────┘

// Round-robin hoặc least-connection balancing
```

### 2. **Horizontal Scaling**

```bash
# Scale API Gateway với PM2
pm2 start dist/server.js -i max  # Số instances = số CPU cores

# Scale với Kubernetes
kubectl scale deployment api-gateway --replicas=5
```

### 3. **Caching Strategy**

```javascript
// Redis caching cho frequent requests
import Redis from 'ioredis';
const redis = new Redis();

const cacheMiddleware = async (req, res, next) => {
  const cacheKey = `api:${req.method}:${req.path}`;
  const cached = await redis.get(cacheKey);
  
  if (cached) {
    return res.json(JSON.parse(cached));
  }
  
  // Cache response
  const originalSend = res.json;
  res.json = function(data) {
    redis.setex(cacheKey, 300, JSON.stringify(data)); // 5 min TTL
    originalSend.call(this, data);
  };
  
  next();
};
```

---

## 🔍 HEALTH CHECKS & MONITORING

### Health Check Endpoint

```javascript
app.get('/health', (_req, res) => {
  res.json({ 
    success: true, 
    message: 'API Gateway is running', 
    timestamp: new Date().toISOString(),
    service: 'api-gateway',
    version: '1.0.0',
    port: PORT 
  });
});

// Response:
// {
//   "success": true,
//   "message": "API Gateway is running",
//   "timestamp": "2025-12-21T10:30:45.123Z",
//   "service": "api-gateway",
//   "version": "1.0.0",
//   "port": 3000
// }
```

### Service Status Check

```javascript
app.get('/api/info', (_req, res) => {
  res.json({
    success: true,
    message: 'Smartbuy API Gateway',
    version: '1.0.0',
    services: {
      user: process.env.USER_SERVICE_URL,
      product: process.env.PRODUCT_SERVICE_URL,
      cart: process.env.CART_SERVICE_URL,
      order: process.env.ORDER_SERVICE_URL,
      payment: process.env.PAYMENT_SERVICE_URL
      // ... other services
    }
  });
});
```

---

## 🐛 ERROR HANDLING

### Error Types & Handling

```javascript
// 1. Service Unavailable (503)
onError: (err, req, res) => {
  console.error(`[PROXY ERROR] ${req.method} ${req.url} ->`, err.message);
  if (!res.headersSent) {
    res.status(503).json({ 
      success: false, 
      message: 'Service unavailable',
      error: err.message 
    });
  }
}

// 2. Not Found (404)
app.use('*', (_req, res) => {
  res.status(404).json({ 
    success: false, 
    message: 'Route not found' 
  });
});

// 3. CORS Error
callback(new Error('Not allowed by CORS'));

// 4. Rate Limit Error (429)
{
  success: false,
  message: 'Too many requests from this IP, please try again after a minute'
}

// 5. Authentication Error (401)
{
  success: false,
  message: 'Invalid or expired token'
}
```

---

## 📊 USE CASES - Ví Dụ Thực Tế

### Use Case 1: Khách hàng xem danh sách sản phẩm

```
1. Client Request:
   GET http://localhost:3000/api/products?category=laptop
   
2. API Gateway:
   ├─ Rate Limit: ✅ OK (10/500 requests)
   ├─ CORS: ✅ Allowed origin
   ├─ Authentication: ⏭️  Skip (public route)
   └─ Proxy to: http://localhost:5002/api/products?category=laptop
   
3. Product Manager Service:
   ├─ Query MongoDB
   └─ Return 20 products
   
4. API Gateway → Client:
   200 OK
   {
     "success": true,
     "products": [...]
   }
```

### Use Case 2: Khách hàng thêm sản phẩm vào giỏ hàng (Protected)

```
1. Client Request:
   POST http://localhost:3000/api/cart/add
   Headers: Authorization: Bearer eyJhbGc...
   Body: { productId: "123", quantity: 2 }
   
2. API Gateway:
   ├─ Rate Limit: ✅ OK
   ├─ CORS: ✅ Allowed
   ├─ Authentication: 
   │  ├─ Extract JWT token
   │  ├─ Verify signature ✅
   │  ├─ Verify with User Service ✅
   │  └─ req.user = { id: '456', role: 'customer' }
   └─ Proxy to: http://localhost:3003/api/cart/add
      Headers: All original headers + user info
      
3. Cart Service:
   ├─ Check user authentication
   ├─ Add to MongoDB
   └─ Return cart
   
4. API Gateway → Client:
   200 OK
   {
     "success": true,
     "cart": {...}
   }
```

### Use Case 3: Admin quản lý sản phẩm (Admin Protected)

```
1. Client Request:
   POST http://localhost:3000/api/products
   Headers: Authorization: Bearer eyJhbGc...
   Body: { name: "iPhone 15", price: 20000000, ... }
   
2. API Gateway:
   ├─ Rate Limit: ✅ OK
   ├─ CORS: ✅ Allowed
   ├─ Authentication:
   │  ├─ Extract JWT token
   │  ├─ Verify signature ✅
   │  ├─ Verify with User Service ✅
   │  └─ req.user = { id: '789', role: 'admin' } ✅
   └─ Proxy to: http://localhost:5002/api/products
   
3. Product Manager Service:
   ├─ Check user.role === 'admin' ✅
   ├─ Create product in MongoDB
   └─ Return product
   
4. API Gateway → Client:
   201 Created
   {
     "success": true,
     "product": {...}
   }
```

### Use Case 4: Rate Limit Exceeded (DDoS Attack)

```
1. Attacker sends 600 requests in 1 minute:
   for i in range(600):
     GET http://localhost:3000/api/products
     
2. API Gateway:
   Request 1-500: ✅ OK
   Request 501:
   ├─ Rate Limit: ❌ EXCEEDED
   └─ Return 429 Too Many Requests
   
3. Response:
   429 Too Many Requests
   {
     "success": false,
     "message": "Too many requests from this IP, 
                 please try again after a minute"
   }
   
4. After 1 minute: Counter reset, requests allowed again
```

---

## 🎯 BEST PRACTICES

### 1. **Single Responsibility**
- API Gateway chỉ làm routing, auth, security
- Business logic ở trong các microservices
- Không query database trực tiếp

### 2. **Timeout Management**
```javascript
timeout: 60000,       // 60 giây cho service phản hồi
proxyTimeout: 60000   // 60 giây cho proxy connection
```

### 3. **Graceful Shutdown**
```javascript
process.on('SIGTERM', () => {
  console.log('SIGTERM signal received: closing HTTP server');
  server.close(() => {
    console.log('HTTP server closed');
  });
});
```

### 4. **Trust Proxy**
```javascript
app.set('trust proxy', true);
// Cho phép hoạt động đúng với Railway/reverse proxies
// Đọc đúng client IP từ X-Forwarded-For header
```

### 5. **Environment-based Configuration**
```javascript
const isProd = process.env.NODE_ENV === 'production';
if (!isProd) {
  app.use(morgan('dev')); // Chỉ log chi tiết ở dev
}
```

---

## 📚 TÀI LIỆU THAM KHẢO

### Dependencies
- **Express**: https://expressjs.com/
- **http-proxy-middleware**: https://github.com/chimurai/http-proxy-middleware
- **Helmet**: https://helmetjs.github.io/
- **CORS**: https://github.com/expressjs/cors
- **Morgan**: https://github.com/expressjs/morgan
- **JWT**: https://jwt.io/

### Related Services
- User Service: Port 3005
- Product Manager Service: Port 5002
- Cart Service: Port 3003
- Order Service: Port 3002
- Payment Service: Port 3004

---

## ✅ CHECKLIST TRIỂN KHAI

- [ ] Cài đặt dependencies: `npm install`
- [ ] Cấu hình `.env` file
- [ ] Set ACCESS_TOKEN_PRIVATE_KEY
- [ ] Cấu hình URLs của các microservices
- [ ] Test health check: `GET /health`
- [ ] Test routing: `GET /api/info`
- [ ] Test authentication flow
- [ ] Test rate limiting
- [ ] Check logs với Morgan
- [ ] Deploy với Docker
- [ ] Setup reverse proxy (Nginx) nếu cần
- [ ] Configure HTTPS với SSL certificate
- [ ] Monitor với PM2 hoặc Kubernetes

---

## 🎉 SUMMARY

API Gateway là **trái tim** của kiến trúc microservices SmartBuy:

✅ **Single Entry Point** - Client chỉ cần 1 URL
✅ **Security Layer** - JWT, Rate Limit, CORS, Helmet
✅ **Smart Routing** - Định tuyến request đến đúng service
✅ **Logging & Monitoring** - Theo dõi mọi request/response
✅ **Scalable** - Dễ dàng scale horizontal
✅ **Maintainable** - Tách biệt concerns, dễ bảo trì

**Tech Stack**: Node.js + TypeScript + Express + http-proxy-middleware

**Happy Coding! 🚀**
