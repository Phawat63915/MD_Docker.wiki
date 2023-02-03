> คำสั่งช่วยเหลือ `<command> --help` สำหรับคำสั่งทั้งหมด 
# Docker CLI
## Container
- `docker ps` แสดงรายการ container เพิ่ม `-a` แสดงรายการทั้งหมดที่มีอยู่ในเครื่อง [views more](google.com)
- `docker run` สำหรับสร้าง container ใหม่และรันคำสั่งใน container นั้น [views more](google.com)
- `docker start` สำหรับเริ่ม container ที่หยุดทำงานแล้ว [views more](google.com)
- `docker stop` สำหรับหยุด container ที่กำลังทำงานอยู่ [views more](google.com)
- `docker stats` สำหรับแสดงสถิติการใช้งานของ container [views more](google.com)
- `docker top` สำหรับแสดง process ที่กำลังทำงานใน container [views more](google.com)
- `docker rm` สำหรับลบ container [views more](google.com)
- `docker rename` สำหรับเปลี่ยนชื่อ container [views more](google.com)
- `docker pause` สำหรับหยุดการทำงานของ container [views more](google.com)
- `docker unpause` สำหรับเริ่มการทำงานของ container [views more](google.com)
- `docker kill` สำหรับสั่งให้ container หยุดทำงาน [views more](google.com)
- `docker inspect` สำหรับแสดงรายละเอียดของ container [views more](google.com)
- `docker ls -l` สำหรับแสดงรายการ container ที่สร้างล่าสุด [views more](google.com)
- `docker ls -a` สำหรับแสดงรายการ container ทั้งหมด [views more](google.com)
- `docker exec` สำหรับรันคำสั่งใน container ที่กำลังทำงานอยู่ [views more](google.com)
- `docker attach` สำหรับเชื่อมต่อ input, output, error stream ของ container ที่กำลังทำงานอยู่ [views more](google.com)

## Image
- `docker image ls` สำหรับดูรายการ image ทั้งหมดที่มีอยู่ในเครื่อง
- `docker image pull` สำหรับดาวน์โหลด image จาก Docker Hub
- `docker image rm` สำหรับลบ image ที่ไม่ได้ใช้งานออกจากเครื่อง
- `docker image tag` สำหรับ tag image ใหม่
- `docker image build` สำหรับสร้าง image ใหม่จาก Dockerfile
- `docker image push` สำหรับอัพโหลด image ไปยัง Docker Hub

## Network
- `docker network ls` สำหรับดูรายการ network ทั้งหมดที่มีอยู่ในเครื่อง
- `docker network create` สำหรับสร้าง network ใหม่
- `docker network rm` สำหรับลบ network ที่ไม่ได้ใช้งานออกจากเครื่อง
- `docker network connect` สำหรับเชื่อม container ไปยัง network
- `docker network disconnect` สำหรับยกเลิกการเชื่อม container ไปยัง network

## Volume
- `docker volume ls` สำหรับดูรายการ volume ทั้งหมดที่มีอยู่ในเครื่อง
- `docker volume create` สำหรับสร้าง volume ใหม่
- `docker volume rm` สำหรับลบ volume ที่ไม่ได้ใช้งานออกจากเครื่อง

# Docker Compose CLI
- `docker-compose config` สำหรับตรวจสอบ syntax ของ compose file
- `docker-compose build` สำหรับสร้าง image จาก compose file
- `docker-compose up` สำหรับรัน container จาก compose file
- `docker-compose stop` สำหรับหยุด container ที่รันจาก compose file
- `docker-compose rm` สำหรับลบ container ที่รันจาก compose file
- `docker-compose down` สำหรับลบ image ที่สร้างจาก compose file

# Daemon CLI
- `dockerd` สำหรับเริ่ม daemon
- `dockerd --stop` สำหรับหยุด daemon
- `dockerd --restart` สำหรับรีสตาร์ท daemon
- `dockerd --reload` สำหรับโหลด daemon ใหม่
- `dockerd --log-level` สำหรับดู log ของ daemon
- `dockerd --config-file` สำหรับเริ่ม daemon ด้วย config ที่กำหนดเอง
- `dockerd --registry-mirror` สำหรับเริ่ม daemon ด้วย registry mirror ที่กำหนดเอง

