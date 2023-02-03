> ดูวิธีใช้คำสั่งด้วย `<command> --help` หรือ [Docker Docs](https://docs.docker.com/engine/reference/run/) เพื่อดูแบบละเอียด
# Docker CLI
- `docker start $(docker ps -a -q)` เริ่ม container ทั้งหมดที่หยุดทำงานแล้ว
- `docker stop $(docker ps -a -q)` หยุด container ทั้งหมดที่กำลังทำงานอยู่
- `docker rm $(docker ps -a -q)` ลบ container ทั้งหมดที่ไม่ได้ใช้งานอยู่
- `docker rmi $(docker images -q)` ลบ image ทั้งหมดที่ไม่ได้ใช้งานอยู่
- `docker network rm $(docker network ls -q)` ลบ network ทั้งหมดที่ไม่ได้ใช้งานอยู่
- `docker volume rm $(docker volume ls -q)` ลบ volume ทั้งหมดที่ไม่ได้ใช้งานอยู่
- `docker system prune` ลบ container, image, network, volume ทั้งหมดที่ไม่ได้ใช้งานอยู่
- `docker system prune -a` ลบ container, image, network, volume ทั้งหมดที่ไม่ได้ใช้งานอยู่ และรวมถึง image ที่ไม่ได้ใช้งานอยู่
- `docker system prune -f` ลบ container, image, network, volume ทั้งหมดที่ไม่ได้ใช้งานอยู่ และรวมถึง image ที่ไม่ได้ใช้งานอยู่ โดยไม่ต้องยืนยัน
- `docker system prune -f --volumes` ลบ container, image, network, volume ทั้งหมดที่ไม่ได้ใช้งานอยู่ และรวมถึง image ที่ไม่ได้ใช้งานอยู่ โดยไม่ต้องยืนยัน และลบ volume ทั้งหมดที่ไม่ได้ใช้งานอยู่
- `docker system df` แสดงข้อมูลของ image, container, volume ที่ไม่ได้ใช้งานอยู่
- `docker system df -v` แสดงข้อมูลของ image, container, volume ที่ไม่ได้ใช้งานอยู่ รวมถึงข้อมูลของ volume ที่ไม่ได้ใช้งานอยู่
- `docker system df -v --format "table {{.Type}}\t{{.Size}}\t{{.Reclaimable}}\t{{.Count}}"` แสดงข้อมูลของ image, container, volume ที่ไม่ได้ใช้งานอยู่ รวมถึงข้อมูลของ volume ที่ไม่ได้ใช้งานอยู่ และแสดงในรูปแบบตาราง

## Container
- `docker ps -a` แสดงรายการ container ทั้งหมด
- `docker start "CONTAINER"` เริ่ม container ที่หยุดทำงานแล้ว
- `docker stop "CONTAINER"` หยุด container ที่กำลังทำงานอยู่
- `docker rm "CONTAINER"` ลบ container
- `docker exec -it "CONTAINER" bin/bash` เข้า shell ใน container
- `docker inspect "CONTAINER"` สำหรับแสดงรายละเอียดของ container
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
