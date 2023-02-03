> คำสั่งช่วยเหลือ `<command> --help` สำหรับคำสั่งทั้งหมด 
# Docker CLI
## Container
- `docker ps -a` แสดงรายการ container ทั้งหมด
- `docker start "CONTAINER"` เริ่ม container ที่หยุดทำงานแล้ว
- `docker stop "CONTAINER"` หยุด container ที่กำลังทำงานอยู่
- `docker rm "CONTAINER"` ลบ container
- `docker exec -it "CONTAINER" bin/bash` เข้า shell ใน container
- `docker inspect "CONTAINER"` สำหรับแสดงรายละเอียดของ container
- `docker run "CONTAINER"` สำหรับสร้าง container ใหม่และรันคำสั่งใน container นั้น
- `docker rename "CONTAINER" "NEW_NAME"` เปลี่ยนชื่อ container
- `docker kill "CONTAINER"` สั่งให้ container หยุดทำงาน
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
- `docker network create` สร้าง network ใหม่
- `docker network rm` ลบ network ที่ไม่ได้ใช้งานออกจากเครื่อง
- `docker network connect` เชื่อม container ไปยัง network
- `docker network disconnect` ยกเลิกการเชื่อม container ไปยัง network

## Volume
- `docker volume ls` ดูรายการ volume ทั้งหมดที่มีอยู่ในเครื่อง
- `docker volume create` สร้าง volume ใหม่
- `docker volume rm` ลบ volume ที่ไม่ได้ใช้งานออกจากเครื่อง

# Docker Compose CLI
- `docker-compose config` ตรวจสอบ syntax ของ compose file
- `docker-compose build` สร้าง image จาก compose file
- `docker-compose up` รัน container จาก compose file
- `docker-compose stop` หยุด container ที่รันจาก compose file
- `docker-compose rm` ลบ container ที่รันจาก compose file
- `docker-compose down` ลบ image ที่สร้างจาก compose file

# Daemon CLI
- `dockerd` เริ่ม daemon
- `dockerd --stop` หยุด daemon
- `dockerd --restart` รีสตาร์ท daemon
- `dockerd --reload` โหลด daemon ใหม่
- `dockerd --log-level` ดู log ของ daemon
- `dockerd --config-file`เริ่ม daemon ด้วย config ที่กำหนดเอง
- `dockerd --registry-mirror` เริ่ม daemon ด้วย registry mirror ที่กำหนดเอง

