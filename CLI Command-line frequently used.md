> **Tip:** ดูวิธีใช้คำสั่งด้วย `<command> --help` หรือ [Docker Docs](https://docs.docker.com/engine/reference/run/) เพื่อดูแบบละเอียด
# Docker CLI
**Delete all containers, images |** `docker system prune -a -f` **networks, and volumes (include unused images)**
```bash
docker stop $(docker ps -aq) && docker rm $(docker ps -aq) && docker rmi $(docker images -aq)
```
**Start all containers**
```bash
docker start $(docker ps -aq)
```
**Stop all containers**
```bash
docker stop $(docker ps -aq)
```
**Connect to container Shell**
> **Note:** ตัวอย่างการเชื่อมต่อ Shell ของ Container ที่ชื่อว่า `my_container` โดยใช้คำสั่ง `docker exec -it my_container bash`
```bash
docker exec -it "CONTAINER" bash
```
<details><summary>To Do Example for Container Shell</summary>

> **Note:** เลือกตัวอย่างที่ต้องการใช้งาน หรือ Pakcage ที่ต้องการติดตั้ง

Install Vim and Nano for Edit File (สำหรับแก้ไขไฟล์ด้วย `vi`, `vim`, `nano`)
```bash
apt-get update -y && apt-get install vim nano -y
```
Install git for Clone Project Github (สำหรับ Clone Project จาก Github `git clone <repo_url>`)
```bash
apt-get update -y && apt-get install git -y
```
Install curl and wget for Download File (สำหรับ Download ไฟล์ด้วย `curl`, `wget`)
```bash
apt-get update -y && apt-get install curl wget -y
```
Install zip and unzip for Compress and Decompress File (สำหรับ Compress และ Decompress ไฟล์ด้วย `zip`, `unzip`)
```bash
apt-get update -y && apt-get install zip unzip -y
```

<!-- 
Install python3
```bash
sudo apt-get install python3 -y
```
Install python3-pip
```bash
sudo apt-get install python3-pip -y
```
Install python3-venv
```bash
sudo apt-get install python3-venv -y
```
Install python3-dev
```bash
sudo apt-get install python3-dev -y
```
Install python3-setuptools
```bash
sudo apt-get install python3-setuptools -y
```
Install python3-wheel
```bash
sudo apt-get install python3-wheel -y
```
Install python3-tk
```bash
sudo apt-get install python3-tk -y
```
Install python3-numpy
```bash
sudo apt-get install python3-numpy -y
```
Install python3-scipy
```bash
sudo apt-get install python3-scipy -y
```
Install python3-matplotlib
```bash
sudo apt-get install python3-matplotlib -y
```
Install python3-pandas
```bash
sudo apt-get install python3-pandas -y
```
Install python3-sklearn
```bash
sudo apt-get install python3-sklearn -y
```
Install python3-skimage
```bash
sudo apt-get install python3-skimage -y
```
Install python3-sympy
```bash
sudo apt-get install python3-sympy -y
```
Install python3-nose
```bash
sudo apt-get install python3-nose -y
```
Install python3-pytest
```bash
sudo apt-get install python3-pytest -y
```
Install python3-pytest-cov
```bash
sudo apt-get install python3-pytest-cov -y
```
Install python3-pytest-xdist
```bash
sudo apt-get install python3-pytest-xdist -y
```
Install python3-pytest-mock
```bash
sudo apt-get install python3-pytest-mock -y
```
Install python3-pytest-forked
```bash
sudo apt-get install python3-pytest-forked -y
```
Install python3-pytest-catchlog
```bash
sudo apt-get install python3-pytest-catchlog -y
```
Install python3-pytest-benchmark
```bash
sudo apt-get install python3-pytest-benchmark -y
```
Install python3-pytest-asyncio
```bash
sudo apt-get install python3-pytest-asyncio -y
```
Install python3-pytest-qt
```bash
sudo apt-get install python3-pytest-qt -y
```
Install python3-pytest-timeout
```bash
sudo apt-get install python3-pytest-timeout -y
```
Install python3-pytest-sugar
```bash
sudo apt-get install python3-pytest-sugar -y
```
Install python3-pytest-instafail
```bash
sudo apt-get install python3-pytest-instafail -y
```
Install python3-pytest-randomly
```bash
sudo apt-get install python3-pytest-randomly -y
```
Install python3-pytest-remotedata
```bash
sudo apt-get install python3-pytest-remotedata -y
```
Install python3-pytest-doctestplus
```bash
sudo apt-get install python3-pytest-doctestplus -y
```
Install python3-pytest-openfiles
```bash
sudo apt-get install python3-pytest-openfiles -y
```
Install python3-pytest-arraydiff
```bash
sudo apt-get install python3-pytest-arraydiff -y
```
Install python3-pytest-astropy
```bash
sudo apt-get install python3-pytest-astropy -y
```
Install python3-pytest-doctestplus
```bash
sudo apt-get install python3-pytest-doctestplus -y
```
Install python3-pytest-openfiles
```bash
sudo apt-get install python3-pytest-openfiles -y
```
Install python3-pytest-arraydiff
```bash
sudo apt-get install python3-pytest-arraydiff -y
```
Install python3-pytest-astropy
```bash
sudo apt-get install python3-pytest-astropy -y
```
Install python3-pytest-astropy-header
```bash
sudo apt-get install python3-pytest-astropy-header -y
``` -->

</details>


## Container
- `docker ps -a` แสดงรายการ container ทั้งหมด หรือ เช็ก port
- `docker start "CONTAINER"` เริ่ม container ที่หยุดทำงานแล้ว
- `docker stop "CONTAINER"` หยุด container ที่กำลังทำงานอยู่
- `docker rm "CONTAINER"` ลบ container
- `docker exec -it "CONTAINER" bin/bash` เข้า shell ใน container
- `docker inspect "CONTAINER"` สำหรับแสดงรายละเอียดของ container
- `docker rename "CONTAINER" "NEW_NAME"` เปลี่ยนชื่อ container
- `docker kill "CONTAINER"` สั่งให้ container หยุดทำงาน กรณี stop ไม่ได้
- `docker stats` แสดง task container
- `docker top` แสดง process ที่กำลังทำงานใน container
- `docker pause "CONTAINER"` หยุดการทำงานของ container
- `docker unpause "CONTAINER"` เริ่มการทำงานของ container

## Image
- `docker image ls -a` ดูรายการ image ทั้งหมดที่มีอยู่ในเครื่อง
- `docker rmi "CONTAINER"` ลบ image
- `docker image push`อัพโหลด image ไปยัง Docker Hub
- `docker image pull` ดาวน์โหลด image จาก Docker Hub

## Network
- `docker network ls` ดูรายการ network ทั้งหมดที่มีอยู่ในเครื่อง
- `docker network create "NAME&ID"` สร้าง network ใหม่
- `docker network rm "NAME&ID"` ลบ network ที่ไม่ได้ใช้งานออกจากเครื่อง
- `docker network connect "NETWORK_NAME&ID" "CONTAINER"` เชื่อม container ไปยัง network
- `docker network disconnect "NETWORK_NAME&ID" "CONTAINER"` ยกเลิกการเชื่อม container ไปยัง network

## Volume
- `docker volume ls` ดูรายการ volume ทั้งหมดที่มีอยู่ในเครื่อง
- `docker volume create "VOLUME_NAME"` สร้าง volume ใหม่
- `docker volume rm "VOLUME_NAME"` ลบ volume ที่ไม่ได้ใช้งานออกจากเครื่อง

# Docker Compose CLI

> **Note:** เวลาใช้ docker-compose ให้เข้าไปที่ directory ที่มี docker-compose.yml อยู่ก่อน

**Up and build | add** `-d` **for run in background**
```bash
docker compose up --build --no-cache
```
**Down delete all container from compose file directory**
```bash
docker compose down --rmi all -v --remove-orphans
```

- `docker compose config` ตรวจสอบ syntax ของ compose file
- `docker compose build` สร้าง image จาก compose file
- `docker compose up` รัน container จาก compose file
- `docker compose stop` หยุด container ที่รันจาก compose file
- `docker compose rm` ลบ container ที่รันจาก compose file
- `docker compose down` ลบ image ที่สร้างจาก compose file
