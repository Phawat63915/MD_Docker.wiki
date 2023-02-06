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
```bash
docker exec -it "CONTAINER" bash
```
<details><summary>Command in Shell Example</summary>

Install vim and nano
```bash
sudo apt-get update -y && sudo apt-get install vim nano -y
```

</details>


## Container
- `docker ps -a` แสดงรายการ container ทั้งหมด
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
