> คำสั่งช่วยเหลือ `<command> --help` สำหรับคำสั่งทั้งหมด 
# Docker CLI
## Container
- `docker ps` แสดงรายการ container เพิ่ม `-a` สำหรับแสดงรายการทั้งหมดที่มีอยู่ในเครื่อง
- `docker container run` สำหรับสร้าง container ใหม่และรันคำสั่งใน container นั้น
- `docker container start` สำหรับเริ่ม container ที่หยุดทำงานแล้ว
- `docker container stop` สำหรับหยุด container ที่กำลังทำงานอยู่
- `docker container stats` สำหรับแสดงสถิติการใช้งานของ container
- `docker container top` สำหรับแสดง process ที่กำลังทำงานใน container
- `docker container rm` สำหรับลบ container
- `docker container rename` สำหรับเปลี่ยนชื่อ container
- `docker container pause` สำหรับหยุดการทำงานของ container
- `docker container unpause` สำหรับเริ่มการทำงานของ container
- `docker container kill` สำหรับสั่งให้ container หยุดทำงาน
- `docker container inspect` สำหรับแสดงรายละเอียดของ container
- `docker container ls -l` สำหรับแสดงรายการ container ที่สร้างล่าสุด
- `docker container ls -a` สำหรับแสดงรายการ container ทั้งหมด
- `docker container exec` สำหรับรันคำสั่งใน container ที่กำลังทำงานอยู่
- `docker container attach` สำหรับเชื่อมต่อ input, output, error stream ของ container ที่กำลังทำงานอยู่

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

