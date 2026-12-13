# Ping Badhon IELTS

GitHub Actions ব্যবহার করে Render-এর free tier server কে active রাখতে এই repository টি প্রতি ঘন্টায় এবং প্রয়োজন অনুযায়ী endpoint ping করে।

## Endpoint

| Endpoint | Schedule | কাজ |
|----------|----------|-----|
| `/health` | প্রতি ৫ মিনিটে | Server alive রাখে |
| `/api/ping-db` | প্রতি ৫ মিনিটে job check করা হলেও ঘন্টায় একবার ping হয় | Database connection alive রাখে |

## কীভাবে কাজ করে

`.github/workflows/ping.yml` ফাইলে scheduled GitHub Actions workflow আছে। `/health` endpoint প্রতি ৫ মিনিটে request পায়। `/api/ping-db` endpoint তখনই ping হয় যখন UTC মিনিট `00` হয় অথবা workflow manually run করা হয়।

প্রতিটি request-এ এই protection আছে:

- `curl` সর্বোচ্চ ৫টি retry চেষ্টা করে
- Retry delay: ১০ সেকেন্ড
- Connection timeout: ১০ সেকেন্ড
- Maximum request timeout: ৬০ সেকেন্ড
- HTTP 4xx/5xx response হলে job fail করে

```yaml
on:
  schedule:
    - cron: '*/5 * * * *'
  workflow_dispatch:
```

## Target Server

**https://badhonielts.onrender.com**

## Manual Trigger

GitHub repository-তে **Actions → Ping Badhon IELTS → Run workflow** নির্বাচন করুন।