> คำสั่งช่วยเหลือ `<command> --help` สำหรับคำสั่งทั้งหมด 
# Docker CLI
## Container
- `docker container ls` หรือ `docker ps` สำหรับแสดงรายการ container ที่กำลังทำงานอยู่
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
- `docker container run -it` สำหรับรันคำสั่งใน container ใหม่
- `docker container run -d` สำหรับรันคำสั่งใน container ใหม่และทำให้ container ทำงานอยู่เบื้องหลัง
- `docker container run -p` สำหรับรันคำสั่งใน container ใหม่และเปิด port ของ container นั้น
- `docker container run -v` สำหรับรันคำสั่งใน container ใหม่และ mount volume ของ container นั้น
- `docker container run --name` สำหรับรันคำสั่งใน container ใหม่และตั้งชื่อ container นั้น
- `docker container run --rm` สำหรับรันคำสั่งใน container ใหม่และลบ container นั้นออกทันทีหลังจากที่ container หยุดทำงาน
- `docker container run --link` สำหรับรันคำสั่งใน container ใหม่และเชื่อมต่อ container นั้นกับ container อื่น
- `docker container run --net` สำหรับรันคำสั่งใน container ใหม่และเชื่อมต่อ container นั้นกับ network ที่กำหนด
- `docker container run --env` สำหรับรันคำสั่งใน container ใหม่และส่งค่า environment ไปยัง container นั้น
- `docker container run --env-file` สำหรับรันคำสั่งใน container ใหม่และส่งค่า environment จากไฟล์ไปยัง container นั้น
- `docker container run --restart` สำหรับรันคำสั่งใน container ใหม่และกำหนดการรัน container นั้นใหม่อีกครั้งหลังจากที่ container หยุดทำงาน
- `docker container run --user` สำหรับรันคำสั่งใน container ใหม่และกำหนด user ที่ใช้ในการรัน container นั้น
- `docker container run --workdir` สำหรับรันคำสั่งใน container ใหม่และกำหนด working directory ของ container นั้น
- `docker container run --entrypoint` สำหรับรันคำสั่งใน container ใหม่และกำหนด entrypoint ของ container นั้น
- `docker container run --privileged` สำหรับรันคำสั่งใน container ใหม่และกำหนด container นั้นเป็น privileged container
- `docker container run --detach` สำหรับรันคำสั่งใน container ใหม่และรัน container นั้นเป็น background process
- `docker container run --publish` สำหรับรันคำสั่งใน container ใหม่และเปิด port ของ container นั้น
- `docker container run --publish-all` สำหรับรันคำสั่งใน container ใหม่และเปิด port ของ container นั้นทั้งหมด
- `docker container run --name` สำหรับรันคำสั่งใน container ใหม่และกำหนดชื่อของ container นั้น
- `docker container run --rm` สำหรับรันคำสั่งใน container ใหม่และลบ container นั้นออกเมื่อ container หยุดทำงาน
- `docker container run --interactive` สำหรับรันคำสั่งใน container ใหม่และเปิด stdin ของ container นั้น
- `docker container run --tty` สำหรับรันคำสั่งใน container ใหม่และเปิด tty ของ container นั้น
- `docker container run --volume` สำหรับรันคำสั่งใน container ใหม่และ mount volume ของ container นั้น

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

