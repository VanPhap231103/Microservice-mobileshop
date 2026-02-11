# 🌐 NGROK - Hướng Dẫn Chi Tiết Cho ChatBot Service

## 📌 Ngrok là gì?

**Ngrok** là một công cụ tạo **secure tunnel** để expose local server ra internet thông qua một URL public.

### Tại sao cần Ngrok cho ChatBot?

Dialogflow cần gửi request đến webhook của bạn để xử lý intent, nhưng:
- ❌ Dialogflow không thể truy cập `localhost:3007`
- ❌ IP local không thể truy cập từ internet
- ✅ **Ngrok tạo URL public** (https://abc123.ngrok.io) → forward request về `localhost:3007`

```
User → Dialogflow → Ngrok URL (public) → Ngrok Tunnel → localhost:3007 (ChatBox Service)
```

---

## 🎯 Tác Dụng Của Ngrok

### 1. **Development & Testing**
- Test webhook ngay trên máy local
- Không cần deploy lên server thật
- Debug realtime với breakpoint

### 2. **Public HTTPS Endpoint**
- Dialogflow yêu cầu **HTTPS** (không chấp nhận HTTP)
- Ngrok tự động cung cấp SSL certificate
- URL format: `https://xxxx-xxx-xxx-xxx.ngrok-free.app`

### 3. **Không Cần Cấu Hình Phức Tạp**
- Không cần mở port router
- Không cần static IP
- Không cần cấu hình DNS

### 4. **Request Inspection**
- Web UI để xem tất cả request/response
- Debug logs chi tiết
- Replay requests để test

---

## 📥 Cài Đặt Ngrok

### Bước 1: Download & Install

#### Windows:
```powershell
# Tải từ: https://ngrok.com/download
# Hoặc dùng Chocolatey:
choco install ngrok
```

#### MacOS:
```bash
brew install ngrok/ngrok/ngrok
```

#### Linux:
```bash
# Download
wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-amd64.tgz
tar xvzf ngrok-v3-stable-linux-amd64.tgz -C /usr/local/bin
```

### Bước 2: Đăng Ký & Authentication

1. Tạo tài khoản miễn phí tại: https://dashboard.ngrok.com/signup
2. Copy authtoken từ: https://dashboard.ngrok.com/get-started/your-authtoken
3. Authenticate:

```bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
```

---

## 🚀 Sử Dụng Ngrok Với ChatBox Service

### Cách 1: Chạy Ngrok Đơn Giản (Recommended)

```bash
# Terminal 1: Chạy ChatBox Service
cd server/chatbox-service
npm run dev
# Service running at http://localhost:3007

# Terminal 2: Chạy Ngrok
ngrok http 3007
```

**Output:**
```
ngrok                                                                   
                                                                        
Session Status                online                                    
Account                       your-email@gmail.com                      
Version                       3.5.0                                     
Region                        United States (us)                        
Latency                       48ms                                      
Web Interface                 http://127.0.0.1:4040                    
Forwarding                    https://abc123-def456.ngrok-free.app -> http://localhost:3007

Connections                   ttl     opn     rt1     rt5     p50     p90
                             0       0       0.00    0.00    0.00    0.00
```

✅ **URL Webhook:** `https://abc123-def456.ngrok-free.app/webhook/dialogflow`

### Cách 2: Ngrok Với Custom Subdomain (Paid Plan)

```bash
ngrok http 3007 --subdomain=smartbuy-chatbot
# URL: https://smartbuy-chatbot.ngrok.io/webhook/dialogflow
```

### Cách 3: Ngrok Config File

Tạo file `ngrok.yml`:

```yaml
version: "2"
authtoken: YOUR_AUTH_TOKEN
tunnels:
  chatbot:
    proto: http
    addr: 3007
    hostname: your-custom-domain.ngrok.io  # Paid plan only
    inspect: true
    bind_tls: true
```

Chạy:
```bash
ngrok start chatbot
```

---

## ⚙️ Cấu Hình Dialogflow Webhook

### Bước 1: Copy Ngrok URL

Sau khi chạy `ngrok http 3007`, copy URL từ terminal:
```
Forwarding: https://abc123-def456.ngrok-free.app
```

### Bước 2: Cấu hình Webhook trong Dialogflow

1. Vào [Dialogflow Console](https://dialogflow.cloud.google.com/)
2. Chọn Agent: `SmartBuy-Assistant`
3. Vào **Fulfillment** (menu bên trái)
4. Enable **Webhook**
5. Điền URL:
   ```
   https://abc123-def456.ngrok-free.app/webhook/dialogflow
   ```
6. **Save**

### Bước 3: Enable Webhook Cho Intent

Với mỗi intent cần xử lý logic:
1. Chọn Intent (VD: `product.search`)
2. Kéo xuống cuối
3. Enable: **Enable webhook call for this intent** ✅
4. **Save**

---

## 🔍 Debug Với Ngrok Web Interface

Ngrok cung cấp Web UI để inspect requests:

```
Mở: http://127.0.0.1:4040
```

### Tính năng:
- 📊 **Request History**: Xem tất cả request từ Dialogflow
- 🔎 **Request Details**: Headers, Body, Query params
- 📤 **Response Details**: Status code, Body, Headers
- 🔁 **Replay**: Gửi lại request để test
- ⏱️ **Timeline**: Thời gian xử lý từng request

### Debug Flow:
1. Test chatbot trên Dialogflow Console
2. Mở ngrok web UI: `http://127.0.0.1:4040`
3. Xem request từ Dialogflow
4. Kiểm tra request body format
5. Xem response từ webhook
6. Fix bugs nếu có

---

## 🛠️ Workflow Phát Triển ChatBot

### 1. Khởi động Services

```bash
# Terminal 1: Start ChatBox Service
cd server/chatbox-service
npm run dev

# Terminal 2: Start Ngrok
ngrok http 3007
```

### 2. Cấu hình Dialogflow
- Copy ngrok URL
- Paste vào Dialogflow Fulfillment
- Enable webhook cho intents

### 3. Test & Debug
```bash
# Terminal 1: Logs từ ChatBox Service
[2025-12-21T10:30:00] POST /webhook/dialogflow
[Intent]: product.search
[Parameters]: {"category": "laptop"}

# Terminal 2: Ngrok logs
POST /webhook/dialogflow    200 OK
```

### 4. Monitor Ngrok Web UI
- Mở `http://127.0.0.1:4040`
- Xem realtime requests
- Debug nếu có lỗi

---

## ⚠️ Lưu Ý Quan Trọng

### 1. **Ngrok URL Thay Đổi Mỗi Lần Restart**
❌ **Problem:**
```bash
# Lần 1:
https://abc123.ngrok-free.app

# Restart ngrok → URL mới:
https://xyz789.ngrok-free.app  ← KHÁC!
```

✅ **Solution:**
- Sau mỗi lần restart ngrok, phải **cập nhật URL trong Dialogflow Fulfillment**
- Hoặc dùng **Paid Plan** để có static subdomain

### 2. **Free Plan Limitations**
- URL thay đổi sau mỗi restart
- Giới hạn 40 connections/phút
- Session timeout sau 2 giờ
- Có thể bị rate limit

### 3. **Production Deployment**
⚠️ **Ngrok chỉ dùng cho Development/Testing**

Khi deploy production:
- Deploy ChatBox Service lên server (Railway, Heroku, AWS, etc.)
- Dùng domain thật: `https://api.smartbuy.com/webhook/dialogflow`
- Không cần ngrok nữa

---

## 🔐 Security Best Practices

### 1. **Xác thực Dialogflow Request**

Trong `webhookController.js`:
```javascript
const validateDialogflowRequest = (req) => {
  // Kiểm tra request từ Dialogflow
  const agentId = req.body?.queryResult?.outputContexts?.[0]?.name;
  if (!agentId || !agentId.includes('projects/YOUR_PROJECT_ID')) {
    throw new Error('Invalid Dialogflow request');
  }
};
```

### 2. **Rate Limiting**

```javascript
const rateLimit = require('express-rate-limit');

const webhookLimiter = rateLimit({
  windowMs: 1 * 60 * 1000, // 1 phút
  max: 30, // 30 requests
  message: 'Too many requests from this IP'
});

app.use('/webhook', webhookLimiter);
```

### 3. **Không Log Sensitive Data**

```javascript
// ❌ BAD
console.log('Request:', req.body);

// ✅ GOOD
console.log('Intent:', req.body.queryResult?.intent?.displayName);
```

---

## 📊 Ngrok Paid Plans (Optional)

### Free Plan
- ✅ HTTPS tunnel
- ✅ Web UI
- ❌ URL thay đổi
- ❌ 40 req/min limit

### Personal Plan ($10/month)
- ✅ Custom subdomain
- ✅ Static URL
- ✅ More connections
- ✅ Reserved domains

### Pro Plan ($20/month)
- ✅ Multiple tunnels
- ✅ IP whitelisting
- ✅ Custom domains
- ✅ Team features

**Recommendation:** Free plan đủ cho development!

---

## 🎯 Quick Start Script

Tạo file `start-dev.sh`:

```bash
#!/bin/bash

# Start ChatBox Service
echo "🚀 Starting ChatBox Service..."
cd server/chatbox-service
npm run dev &

# Wait for service to start
sleep 3

# Start Ngrok
echo "🌐 Starting Ngrok..."
ngrok http 3007

# Keep script running
wait
```

Chạy:
```bash
chmod +x start-dev.sh
./start-dev.sh
```

---

## 📝 Checklist Setup Ngrok

- [ ] Cài đặt ngrok
- [ ] Đăng ký tài khoản ngrok
- [ ] Authenticate với authtoken
- [ ] Chạy ChatBox Service (`npm run dev`)
- [ ] Chạy ngrok (`ngrok http 3007`)
- [ ] Copy ngrok URL
- [ ] Paste vào Dialogflow Fulfillment
- [ ] Enable webhook cho intents
- [ ] Test chatbot
- [ ] Mở ngrok Web UI để debug

---

## 🔗 Resources

- **Ngrok Website:** https://ngrok.com/
- **Ngrok Docs:** https://ngrok.com/docs
- **Ngrok Dashboard:** https://dashboard.ngrok.com/
- **Dialogflow Console:** https://dialogflow.cloud.google.com/
- **Web UI:** http://127.0.0.1:4040 (sau khi chạy ngrok)

---

## ❓ Troubleshooting

### Lỗi: "ERR_NGROK_6022"
```
Ngrok session expired
```
**Fix:** Authenticate lại
```bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
```

### Lỗi: "Connection Refused"
```
Failed to connect to localhost:3007
```
**Fix:** Đảm bảo ChatBox Service đang chạy
```bash
cd server/chatbox-service
npm run dev
```

### Lỗi: Dialogflow không gọi webhook
**Check:**
1. URL trong Fulfillment đúng chưa?
2. Intent có enable webhook chưa?
3. Ngrok có đang chạy không?
4. ChatBox Service có lỗi không?

### Lỗi: 502 Bad Gateway
**Fix:**
- Restart ChatBox Service
- Restart Ngrok
- Check logs trong ngrok Web UI

---

## 💡 Tips & Tricks

### 1. **Copy URL Nhanh**
```bash
# Lấy ngrok URL từ API
curl http://127.0.0.1:4040/api/tunnels | grep -o 'https://[^"]*'
```

### 2. **Auto-restart Ngrok**
Dùng `nodemon` hoặc `pm2`:
```bash
pm2 start "ngrok http 3007" --name chatbot-tunnel
```

### 3. **Share Ngrok URL**
```bash
# Gửi URL qua email/slack tự động
ngrok http 3007 | grep -o 'https://[^"]*' | mail -s "Ngrok URL" team@company.com
```

---

## 🎉 Summary

- ✅ Ngrok tạo **public URL** để Dialogflow gọi webhook
- ✅ Chỉ dùng cho **development/testing**
- ✅ Free plan đủ dùng
- ✅ Nhớ cập nhật URL trong Dialogflow sau mỗi restart
- ✅ Dùng Web UI để debug
- ✅ Production: Deploy lên server thật, không dùng ngrok

**Happy Chatbot Development! 🤖✨**
