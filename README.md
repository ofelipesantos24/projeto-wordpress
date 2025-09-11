# 🌐 Projeto WordPress na AWS  

Este projeto implementa uma arquitetura **escalável, segura e tolerante a falhas** para hospedar uma aplicação **WordPress** na **AWS**.  

---

## 📌 Arquitetura  

### 🔹 VPC  
- **Nome:** `projeto-wordpress-vpc`  
- **CIDR:** `10.0.0.0/16`  
- Ambiente isolado para hospedar todos os recursos.  

### 🔹 Sub-redes e Gateways  
- **Sub-redes públicas**  
  - `projeto-wordpress-subnet-public1`  
  - `projeto-wordpress-subnet-public2`  
  Hospedam o **Application Load Balancer (ALB)**.  

- **Sub-redes privadas**  
  - `projeto-wordpress-subnet-private1`  
  - `projeto-wordpress-subnet-private2`  
  Hospedam **EC2 (WordPress)** e **RDS**.  

- **Gateways**  
  - **Internet Gateway** → acesso externo das sub-redes públicas.  
  - **NAT Gateway + Elastic IP** → saída das sub-redes privadas para atualizações.  

---

### 🔹 Banco de Dados RDS  
- **Nome:** `db-projeto`  
- **Instância:** `db.t3g.micro`  
- **Multi-AZ:** desativado (projeto didático).  
- **Segurança:** acesso permitido apenas pelas instâncias EC2.  

---

### 🔹 Amazon EFS  
- Sistema de arquivos centralizado para armazenar uploads do WordPress.  
- Compartilhado entre todas as instâncias EC2.  
- Escalável e tolerante a falhas.  

---

### 🔹 Launch Template  
- **Nome:** `wordpress`  
- **Instância:** `t2.micro`  
- **AMI:** Amazon Linux 2  
- **Configuração:** grupos de segurança, rede e script `user-data`.  

#### 📜 Script utilizado:
```bash
#!/bin/bash
yum update -y

# Instala Apache e PHP
amazon-linux-extras install -y lamp-mariadb10.2-php7.2
yum install -y httpd php-mysqlnd

# Instala EFS utils
yum install -y amazon-efs-utils

# Baixa e configura WordPress
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
mv wordpress /var/www/html/
rm -f latest.tar.gz

# Configura wp-config.php
cp /var/www/html/wp-config-sample.php /var/www/html/wp-config.php
sed -i "s/database_name_here/NOME_DB/g" /var/www/html/wp-config.php
sed -i "s/username_here/USUARIO_DB/g" /var/www/html/wp-config.php
sed -i "s/password_here/SENHA_DB/g" /var/www/html/wp-config.php
sed -i "s/localhost/SUA_URL_RDS/g" /var/www/html/wp-config.php

# Configura diretórios e permissões
mkdir -p /var/www/html/wp-content/uploads
chown -R apache:apache /var/www/html
chmod -R 775 /var/www/html

# Monta EFS
mount -t efs -o tls SUA_ID_EFS:/ /var/www/html/wp-content/uploads/
```
🔹 Load Balancer (ALB)

Distribui tráfego entre instâncias EC2.

Associado às sub-redes públicas.

Listener HTTP (porta 80).

Health Check para monitorar instâncias.

 
🔹 Auto Scaling Group (ASG)

Baseado no Launch Template.

Associado ao ALB.

Executa nas sub-redes privadas.

Ajusta dinamicamente a quantidade de instâncias EC2 conforme a carga (CPU). 



                  ┌───────────────────────┐
                  │       Internet        │
                  └──────────┬────────────┘
                             │
                  ┌──────────▼───────────┐
                  │  Application Load    │
                  │      Balancer        │
                  └──────────┬───────────┘
                             │
                ┌────────────┴────────────┐
                │                         │
   ┌────────────▼────────────┐  ┌─────────▼───────────┐
   │       EC2 (WordPress)   │  │     EC2 (WordPress) │
   │  Auto Scaling Group      │  │  Auto Scaling Group │
   └────────────┬────────────┘  └─────────┬───────────┘
                │                         │
                └────────────┬────────────┘
                             │
                     ┌───────▼─────────┐
                     │       EFS       │
                     │  Uploads WP     │
                     └─────────────────┘

                ┌─────────────────────────┐
                │          RDS            │
                │ Banco de Dados MySQL    │
                └─────────────────────────┘
                  ┌───────────────────────┐
                  │       Internet        │
                  └──────────┬────────────┘
                             │
                  ┌──────────▼───────────┐
                  │  Application Load    │
                  │      Balancer        │
                  └──────────┬───────────┘
                             │
                ┌────────────┴────────────┐
                │                         │
   ┌────────────▼────────────┐  ┌─────────▼───────────┐
   │       EC2 (WordPress)   │  │     EC2 (WordPress) │
   │  Auto Scaling Group      │  │  Auto Scaling Group │
   └────────────┬────────────┘  └─────────┬───────────┘
                │                         │
                └────────────┬────────────┘
                             │
                     ┌───────▼─────────┐
                     │       EFS       │
                     │  Uploads WP     │
                     └─────────────────┘

                ┌─────────────────────────┐
                │          RDS            │
                │ Banco de Dados MySQL    │
                └─────────────────────────┘




## 🎯 Resultado Final  

No fim, a arquitetura entrega:  

- 🔒 **Segurança** → Banco de dados isolado em sub-rede privada, acesso controlado por Security Groups.  
- 📈 **Escalabilidade** → Auto Scaling Group ajusta automaticamente a quantidade de instâncias EC2 conforme a demanda.  
- ⚡ **Alta Disponibilidade** → Application Load Balancer distribui o tráfego e garante que apenas instâncias saudáveis recebam conexões.  
- 🗂️ **Armazenamento Compartilhado** → Amazon EFS mantém todos os arquivos do WordPress sincronizados entre as instâncias.  
- 💰 **Custo Otimizado** → Configuração enxuta, usando instâncias pequenas e sem Multi-AZ para fins didáticos.  
- 🌍 **WordPress pronto para uso** → aplicação acessível via Load Balancer, com banco de dados e uploads funcionando de forma integrada.  
