Berikut adalah langkah-langkah untuk **hosting web app "Elis" menggunakan GitHub** dan **deployment ke VPS** berbasis **Ubuntu 22.04** dengan **Nginx, Gunicorn,** dan **MariaDB**:

### 1. **Buat Repository di GitHub untuk Web App**
   - Buat repository baru di GitHub untuk menyimpan source code aplikasi Flask.
   - Clone repository tersebut ke server VPS atau lokal dengan menggunakan perintah:
     ```bash
     git clone https://github.com/FadhilPrawira/ta-elis.git
     cd ta-elis
     ```

### 2. **Menyiapkan VPS dan Menginstal Dependensi**
   - Update VPS dan instal dependensi yang diperlukan seperti `pip`, `MariaDB`, `Nginx`, dan `Gunicorn`:
     ```bash
     sudo apt update
     sudo apt install python3-pip mariadb-server nginx gunicorn3
     ```

### 3. **Konfigurasi DNS dan Domain**
   - Beli domain dari penyedia domain seperti Namecheap atau lainnya.
   - Tambahkan **A record** pada DNS Management untuk domain dan subdomain:
     - A record untuk domain `@` mengarah ke alamat IP server.
     - A record untuk `www` mengarah ke alamat IP server.
   - Tunggu propagasi DNS, ini bisa memakan waktu hingga 48 jam.

### 4. **Setting Database (MariaDB)**
   - Instal dan konfigurasikan MariaDB:
     ```bash
     sudo mysql_secure_installation
     ```
   - Buat database dan user baru untuk aplikasi:
     ```bash
     CREATE DATABASE sql6709970;
     CREATE USER 'padmin'@'localhost' IDENTIFIED BY 'gTUGfbb99U';
     GRANT ALL PRIVILEGES ON sql6709970.* TO 'padmin'@'localhost';
     ```

### 5. **Instalasi Dependensi Python dan Setup Flask**
   - Instal semua package yang dibutuhkan oleh Flask dan proyek Elis:
     ```bash
     pip3 install Werkzeug==2.2.2 Flask==2.1.3 Flask-MySQLdb==1.0.1 Flask-Login==0.6.3 numpy==1.26.4 opencv_python==4.8.1.78 matplotlib==3.8.2 joblib scikit-learn==1.5.1 ultralytics==8.2.50 --no-cache-dir
     ```

### 6. **Konfigurasi Nginx untuk Flask**
   - Edit file Nginx config `/etc/nginx/sites-enabled/flask_app` untuk mengatur proxy_pass ke Flask:
     ```bash
     server {
         listen 80;
         client_max_body_size 16M;
         server_name tamonitoringkabel.my.id www.tamonitoringkabel.my.id;
         location / {
             proxy_pass http://127.0.0.1:5000;
             proxy_set_header Host $host;
             proxy_set_header X-Real-IP $remote_addr;
             proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
         }
     }
     ```
   - Tes konfigurasi Nginx dan reload:
     ```bash
     sudo nginx -t
     sudo systemctl reload nginx
     ```

### 7. **Menjalankan Flask dengan Gunicorn**
   - Jalankan Flask menggunakan Gunicorn secara manual untuk testing:
     ```bash
     gunicorn3 --bind 0.0.0.0:5000 --timeout 600 app:app
     ```
   - Setelah sukses, jalankan Gunicorn sebagai daemon:
     ```bash
     gunicorn3 --bind 0.0.0.0:5000 --timeout 600 app:app --daemon
     ```

### 8. **Mengatur Gunicorn sebagai Service di Systemd**
   - Buat file service baru di `/etc/systemd/system/web_elis_rara.service`:
     ```bash
     [Unit]
     Description=Python app.py service for web_elis_rara
     After=network.target

     [Service]
     User=ta-elisrara
     Group=ta-elisrara
     WorkingDirectory=/var/www/ta-elis
     ExecStart=/usr/bin/gunicorn3 --bind 0.0.0.0:5000 --worker-class gevent --timeout 600 app:app
     Restart=always

     [Install]
     WantedBy=multi-user.target
     ```
   - Reload systemd dan mulai service:
     ```bash
     sudo systemctl daemon-reload
     sudo systemctl start web_elis_rara
     sudo systemctl enable web_elis_rara
     ```

### 9. **Install PHPMyAdmin (Opsional)**
   - Jika memerlukan PHPMyAdmin, instal dan konfigurasikan:
     ```bash
     sudo apt install phpmyadmin php8.1-fpm
     sudo nano /etc/nginx/snippets/phpmyadmin.conf
     ```
   - Tambahkan konfigurasi ini ke file Nginx kamu untuk mengakses PHPMyAdmin.

### 10. **Setting SSL/HTTPS dengan Certbot**
   - Instal Certbot untuk SSL:
     ```bash
     sudo snap install --classic certbot
     sudo certbot --nginx -d tamonitoringkabel.my.id -d www.tamonitoringkabel.my.id
     ```
   - Certbot akan mengelola SSL secara otomatis dan mengaktifkan HTTPS di domainmu.

Dengan langkah-langkah ini, aplikasi web Flask "Elis" akan berhasil dideploy di VPS dengan Nginx dan Gunicorn, serta dilengkapi dengan database MariaDB dan SSL untuk keamanan.
