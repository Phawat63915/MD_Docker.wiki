> คำสั่งช่วยเหลือ `<command> --help` สำหรับคำสั่งทั้งหมด 
# Docker CLI
## Container
- `docker`
    - `ps -a` แสดงรายการ container ทั้งหมด
    - `start "CONTAINER"` เริ่ม container ที่หยุดทำงานแล้ว
    - `stop "CONTAINER"` หยุด container ที่กำลังทำงานอยู่
    - `rm "CONTAINER"` ลบ container
    - `exec -it "CONTAINER" bin/bash` เข้า shell ใน container
    - `inspect "CONTAINER"` สำหรับแสดงรายละเอียดของ container
    - `rename "CONTAINER" "NEW_NAME"` เปลี่ยนชื่อ container
    - `kill "CONTAINER"` สั่งให้ container หยุดทำงาน
    - `stats` แสดง task container
    - `top` แสดง process ที่กำลังทำงานใน container
    - `pause "CONTAINER"` หยุดการทำงานของ container
    - `unpause "CONTAINER"` เริ่มการทำงานของ container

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
> เวลาใช้ docker-compose ให้เข้าไปที่ directory ที่มี docker-compose.yml อยู่ก่อน
- `docker-compose config` ตรวจสอบ syntax ของ compose file
- `docker-compose build` สร้าง image จาก compose file
- `docker-compose up` รัน container จาก compose file
- `docker-compose stop` หยุด container ที่รันจาก compose file
- `docker-compose rm` ลบ container ที่รันจาก compose file
- `docker-compose down` ลบ image ที่สร้างจาก compose file
