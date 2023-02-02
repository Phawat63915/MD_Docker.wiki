> คำสั่งช้วยเหลือ `<command> --help` สำหรับคำสั่งทั้งหมด 
# Docker CLI
## Container
#### List containers
`docker container ls` หรือ `docker ps` สำหรับแสดงรายการ container ที่กำลังทำงานอยู่
#### Run a command in a new container
`docker container run` สำหรับสร้าง container ใหม่และรันคำสั่งใน container นั้น
#### Start one or more stopped containers
`docker container start` สำหรับเริ่ม container ที่หยุดทำงานแล้ว
#### Stop one or more running containers
`docker container stop` สำหรับหยุด container ที่กำลังทำงานอยู่
#### Display a live stream of container(s) resource usage statistics
`docker container stats` สำหรับแสดงสถิติการใช้งานของ container
#### Show the running processes of a container
`docker container top` สำหรับแสดง process ที่กำลังทำงานใน container
#### Remove one or more containers
`docker container rm` สำหรับลบ container
#### Rename a container
`docker container rename` สำหรับเปลี่ยนชื่อ container
#### Pause all processes within one or more containers
`docker container pause` สำหรับหยุดการทำงานของ container
#### Unpause all processes within one or more containers
`docker container unpause` สำหรับเริ่มการทำงานของ container
#### Kill one or more running containers
`docker container kill` สำหรับสั่งให้ container หยุดทำงาน
#### Display detailed information on one or more containers
`docker container inspect` สำหรับแสดงรายละเอียดของ container
#### Display the latest created container, including non-running ones
`docker container ls -l` สำหรับแสดงรายการ container ที่สร้างล่าสุด
#### List containers
`docker container ls -a` สำหรับแสดงรายการ container ทั้งหมด
#### Run a command in a running container
`docker container exec` สำหรับรันคำสั่งใน container ที่กำลังทำงานอยู่
#### Attach local standard input, output, and error streams to a running container
`docker container attach` สำหรับเชื่อมต่อ input, output, error stream ของ container ที่กำลังทำงานอยู่
#### Run a command in a new container
`docker container run -it` สำหรับรันคำสั่งใน container ใหม่

`docker container run -d` สำหรับรันคำสั่งใน container ใหม่และทำให้ container ทำงานอยู่เบื้องหลัง

`docker container run -p` สำหรับรันคำสั่งใน container ใหม่และเปิด port ของ container นั้น

`docker container run -v` สำหรับรันคำสั่งใน container ใหม่และ mount volume ของ container นั้น

`docker container run --name` สำหรับรันคำสั่งใน container ใหม่และตั้งชื่อ container นั้น

`docker container run --rm` สำหรับรันคำสั่งใน container ใหม่และลบ container นั้นออกทันทีหลังจากที่ container หยุดทำงาน

`docker container run --link` สำหรับรันคำสั่งใน container ใหม่และเชื่อมต่อ container นั้นกับ container อื่น

`docker container run --net` สำหรับรันคำสั่งใน container ใหม่และเชื่อมต่อ container นั้นกับ network ที่กำหนด

`docker container run --env` สำหรับรันคำสั่งใน container ใหม่และส่งค่า environment ไปยัง container นั้น

`docker container run --env-file` สำหรับรันคำสั่งใน container ใหม่และส่งค่า environment จากไฟล์ไปยัง container นั้น

`docker container run --restart` สำหรับรันคำสั่งใน container ใหม่และกำหนดการรัน container นั้นใหม่อีกครั้งหลังจากที่ container หยุดทำงาน

`docker container run --user` สำหรับรันคำสั่งใน container ใหม่และกำหนด user ที่ใช้ในการรัน container นั้น

`docker container run --workdir` สำหรับรันคำสั่งใน container ใหม่และกำหนด working directory ของ container นั้น

`docker container run --entrypoint` สำหรับรันคำสั่งใน container ใหม่และกำหนด entrypoint ของ container นั้น

`docker container run --privileged` สำหรับรันคำสั่งใน container ใหม่และกำหนด container นั้นเป็น privileged container

`docker container run --detach` สำหรับรันคำสั่งใน container ใหม่และรัน container นั้นเป็น background process

`docker container run --publish` สำหรับรันคำสั่งใน container ใหม่และเปิด port ของ container นั้น

`docker container run --publish-all` สำหรับรันคำสั่งใน container ใหม่และเปิด port ของ container นั้นทั้งหมด

`docker container run --name` สำหรับรันคำสั่งใน container ใหม่และกำหนดชื่อของ container นั้น

`docker container run --rm` สำหรับรันคำสั่งใน container ใหม่และลบ container นั้นออกเมื่อ container หยุดทำงาน

`docker container run --interactive` สำหรับรันคำสั่งใน container ใหม่และเปิด stdin ของ container นั้น

`docker container run --tty` สำหรับรันคำสั่งใน container ใหม่และเปิด tty ของ container นั้น

`docker container run --volume` สำหรับรันคำสั่งใน container ใหม่และ mount volume ของ container นั้น

## Image
#### List images
`docker image ls` สำหรับดูรายการ image ทั้งหมดที่มีอยู่ในเครื่อง
#### Pull image
`docker image pull` สำหรับดาวน์โหลด image จาก Docker Hub
#### Remove image
`docker image rm` สำหรับลบ image ที่ไม่ได้ใช้งานออกจากเครื่อง
#### Tag image
`docker image tag` สำหรับ tag image ใหม่
#### Build image
`docker image build` สำหรับสร้าง image ใหม่จาก Dockerfile
#### Push image
`docker image push` สำหรับอัพโหลด image ไปยัง Docker Hub

## Network
#### List networks
`docker network ls` สำหรับดูรายการ network ทั้งหมดที่มีอยู่ในเครื่อง
#### Create network
`docker network create` สำหรับสร้าง network ใหม่
#### Remove network
`docker network rm` สำหรับลบ network ที่ไม่ได้ใช้งานออกจากเครื่อง
#### Connect container to network
`docker network connect` สำหรับเชื่อม container ไปยัง network
#### Disconnect container from network
`docker network disconnect` สำหรับยกเลิกการเชื่อม container ไปยัง network

## Volume
#### List volumes
`docker volume ls` สำหรับดูรายการ volume ทั้งหมดที่มีอยู่ในเครื่อง
#### Create volume
`docker volume create` สำหรับสร้าง volume ใหม่
#### Remove volume
`docker volume rm` สำหรับลบ volume ที่ไม่ได้ใช้งานออกจากเครื่อง

# Docker Compose CLI
## Compose file
#### Validate compose file
`docker-compose config` สำหรับตรวจสอบ syntax ของ compose file
#### Build images
`docker-compose build` สำหรับสร้าง image จาก compose file
#### Run containers
`docker-compose up` สำหรับรัน container จาก compose file
#### Stop containers
`docker-compose stop` สำหรับหยุด container ที่รันจาก compose file
#### Remove containers
`docker-compose rm` สำหรับลบ container ที่รันจาก compose file
#### Remove images
`docker-compose down` สำหรับลบ image ที่สร้างจาก compose file

# Daemon CLI
## Daemon
#### Start daemon
`dockerd` สำหรับเริ่ม daemon
#### Stop daemon
`dockerd --stop` สำหรับหยุด daemon
#### Restart daemon
`dockerd --restart` สำหรับรีสตาร์ท daemon
#### Reload daemon
`dockerd --reload` สำหรับโหลด daemon ใหม่
#### Show daemon logs
`dockerd --log-level` สำหรับดู log ของ daemon
#### Start daemon with custom config
`dockerd --config-file` สำหรับเริ่ม daemon ด้วย config ที่กำหนดเอง
#### Start daemon with custom registry mirror
`dockerd --registry-mirror` สำหรับเริ่ม daemon ด้วย registry mirror ที่กำหนดเอง

