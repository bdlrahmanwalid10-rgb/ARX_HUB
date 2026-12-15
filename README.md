# ARX HUB

ARX HUB هو مشروع لإدارة الشبكة المنزلية والتحكم في استهلاك الإنترنت لكل جهاز.

## المزايا
- إدارة حصص استهلاك الإنترنت لكل جهاز.
- التحكم في السرعة وتوزيع النطاق الترددي.
- إدارة قواعد الجدار الناري.
- تكامل DHCP وDNS عبر dnsmasq.
- لوحة تحكم ويب ومراقبة الشبكة.

## المتطلبات
- Linux متوافق مع حزم Debian.
- معمارية amd64.
- صلاحيات sudo.
- الاعتماديات: dnsmasq, nftables, iproute2, kmod, ppp, ca-certificates, python3, python3-venv, python3-pip, gpgv.

## التثبيت
```bash
sudo apt update
sudo apt install ./arxhub.deb
```

لوحة التحكم تستخدم المنفذ 8080 افتراضيًا حسب إعدادات الحزمة. استخدم عنوان IP الفعلي لواجهة LAN، مثال:
`http://192.168.2.1:8080`

## فحص الخدمة
```bash
sudo systemctl status quota-gateway
sudo journalctl -u quota-gateway -n 100 --no-pager
```

## بنية المستودع
```text
ARX_HUB/
├── README.md
├── CHANGELOG.md
├── SECURITY.md
├── SHA256SUMS
├── PACKAGE-NOTE.txt
├── arxhub.deb
└── docs/
    ├── INSTALLATION.md
    └── NETWORK-TOPOLOGY.md
```

## تنبيه
ملف DEB هو حزمة تثبيت وليس الشيفرة المصدرية الكاملة. وجود آلية تحديث داخل البرنامج لا يعني أن هذا المستودع هو مصدر التحديث المعتمد؛ يجب مراجعة إعدادات التحديث والتوقيعات قبل تفعيلها.
