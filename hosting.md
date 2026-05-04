# Hosting a Web App 


## 1. Backend hosting

- Run your backend (API, auth, DB access) on:
- Amazon EC2 (common)
- Optionally put Nginx in front for routing, HTTPS, etc.

> This is your origin for dynamic data

---

## 2. Frontend hosting

- Build your React app → static files (HTML, JS, CSS)
- Upload to: Amazon S3
- Serve via: Amazon CloudFront

> This is your static origin + CDN delivery


---

## 3. Where code actually runs

- React app → runs in user’s browser
- Backend → runs on EC2 server


> S3/CloudFront only deliver files, they don’t execute your app


---

## 4. Domain setup (important)

- Let’s say your domain is: yourdomain.com

Use subdomains:
- www.yourdomain.com → frontend (CloudFront)
- api.yourdomain.com → backend (EC2)


> Managed via: Amazon Route 53 (or any DNS provider)



---

## 5. DNS resolution flow

- When a user opens: www.yourdomain.com
- DNS does: Maps domain → CloudFront
- Then: CloudFront returns an IP address (shared!)
 

---

## 6. Shared CDN IP (key concept)

> Yes — many websites share the same CDN IP.

How it still works:
 
1. Browser sends request: Host: www.yourdomain.com
2. CloudFront checks: “Which distribution owns this domain?”
3. Routes to your frontend



---

## 7. Edge vs Origin

Edge (CDN):

> Amazon CloudFront

- Located globally
- Caches content
- Fast delivery


Origin (source of truth):

> Amazon S3 → frontend files

> Amazon EC2 → backend APIs



---

8. Full request flow

> Frontend: User → DNS → CloudFront (edge) → S3 (origin) → back to user

> Backend (API call): Browser → api.yourdomain.com → EC2 → response

