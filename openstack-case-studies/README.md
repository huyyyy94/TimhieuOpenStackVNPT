
# OpenStack – Case Studies

## 1. Nova – Compute Service

Nova chịu trách nhiệm quản lý vòng đời máy ảo, bao gồm tạo, khởi động, tắt, xóa và quản lý tài nguyên của Instance.

### Case 1.1 – VM không thể truy cập Internet

**Vấn đề:**

Sau khi tạo VM thành công, máy ảo không thể truy cập Internet hoặc không ping được Gateway.

**Nguyên nhân cần kiểm tra:**
- VM chưa được gắn đúng Network hoặc Subnet.
- Security Group chưa cho phép ICMP.
- Neutron Router chưa kết nối External Network.
- Provider Network hoặc OVS cấu hình sai.
- Gateway hoặc Firewall chưa có route phù hợp.

**Hướng xử lý:**
1. Kiểm tra IP và Default Gateway bên trong VM.
2. Kiểm tra Network, Subnet và Port.
3. Kiểm tra Router Interface và External Gateway.
4. Kiểm tra Neutron Agents.
5. Kiểm tra `br-ex`, `br-int` và `bridge_mappings`.
6. Kiểm tra route và Firewall bên ngoài.

**Lệnh kiểm tra:**

```bash
openstack server show <VM_ID>
openstack port list --server <VM_ID>
openstack router show <ROUTER_ID>
openstack network agent list
ovs-vsctl show
ip route
```

**Kết luận:**

VM có trạng thái ACTIVE không đồng nghĩa với việc VM đã có kết nối mạng. Cần kiểm tra toàn bộ đường đi từ VM đến Gateway vật lý.

---

### Case 1.2 – VM không SSH hoặc Ping được

**Vấn đề:**

VM đã được tạo thành công và có địa chỉ IP nhưng không thể SSH từ bên ngoài hoặc không thể Ping tới VM.

**Nguyên nhân cần kiểm tra:**
- Security Group chưa cho phép ICMP hoặc TCP port 22.
- Firewall bên trong hệ điều hành VM chặn kết nối.
- SSH Service chưa hoạt động.
- VM chưa có Floating IP hoặc chưa có đường định tuyến phù hợp.
- Router hoặc Firewall bên ngoài chưa có route đến mạng VM.

**Hướng xử lý:**
1. Kiểm tra trạng thái Instance và địa chỉ IP.
2. Kiểm tra Security Group.
3. Kiểm tra SSH Service bên trong VM.
4. Kiểm tra Firewall của hệ điều hành.
5. Kiểm tra Floating IP, Router và đường định tuyến.

**Lệnh kiểm tra:**

```bash
openstack server show <VM_ID>
openstack security group rule list <SG_ID>
openstack floating ip list

systemctl status ssh
ss -lntp | grep :22
ip route
```

**Kết luận:**

Không SSH được không nhất thiết là lỗi của Nova. Cần xác định lỗi nằm ở Security Group, hệ điều hành VM hay đường truyền mạng bên ngoài.

---

### Case 1.3 – Khởi tạo VM từ Volume thay vì Image

**Vấn đề:**

Cần tạo VM sử dụng Volume làm ổ đĩa khởi động thay vì khởi động trực tiếp từ Image.

**Cơ chế:**

Nova hỗ trợ hai phương thức:
- Boot from Image: Sử dụng Image để tạo ổ đĩa hệ thống.
- Boot from Volume: Sử dụng Volume do Cinder quản lý làm ổ đĩa hệ thống.

**Hướng xử lý:**
1. Tạo Volume từ Image.
2. Đảm bảo Volume có trạng thái `available` và có thể boot.
3. Khi tạo VM, lựa chọn Volume làm Boot Source.
4. Kiểm tra Volume đã được gắn vào VM.

**Lệnh tham khảo:**

```bash
openstack volume create \
  --image <IMAGE_ID> \
  --size 20 \
  <VOLUME_NAME>

openstack server create \
  --flavor <FLAVOR_ID> \
  --network <NETWORK_ID> \
  --volume <VOLUME_ID> \
  <VM_NAME>
```

**Kết luận:**

Boot from Volume giúp quản lý ổ đĩa độc lập với vòng đời Instance, đồng thời hỗ trợ các hoạt động như Snapshot và Backup thông qua Cinder.

---

### Case 1.4 – Giới hạn Disk I/O và Network Bandwidth cho VM

**Vấn đề:**

Cần giới hạn tốc độ đọc/ghi Disk và băng thông mạng của VM nhằm tránh một Instance sử dụng quá nhiều tài nguyên Compute Node.

**Cơ chế:**

Nova và Hypervisor hỗ trợ một số cơ chế giới hạn tài nguyên thông qua Flavor Extra Specs.

Các giới hạn cần quan tâm:

| Nhóm | Tham số |
|---|---|
| Disk Read | `quota:disk_read_bytes_sec` |
| Disk Write | `quota:disk_write_bytes_sec` |
| Disk Read IOPS | `quota:disk_read_iops_sec` |
| Disk Write IOPS | `quota:disk_write_iops_sec` |
| Network Inbound | `quota:vif_inbound_average` |
| Network Outbound | `quota:vif_outbound_average` |

**Ví dụ giới hạn Disk Write:**

```bash
openstack flavor set <FLAVOR_NAME> \
  --property quota:disk_write_bytes_sec=10485760
```

Giá trị trên tương đương 10 MiB/s.

**Hướng kiểm tra:**
- Kiểm tra Extra Specs của Flavor.
- Kiểm tra khả năng hỗ trợ của Hypervisor và Compute Driver.
- Sử dụng công cụ benchmark Disk.
- Sử dụng iperf3 để kiểm tra Network Bandwidth.

**Kết luận:**

Giới hạn Disk I/O và Network Bandwidth giúp kiểm soát tài nguyên của VM. Cần xác minh khả năng hỗ trợ và kiểm tra tốc độ thực tế sau khi cấu hình.

---

## 2. Neutron – Networking Service

Neutron chịu trách nhiệm quản lý hệ thống mạng ảo trong OpenStack, bao gồm Network, Subnet, Router, Port, Security Group và kết nối giữa VM với hạ tầng bên ngoài.

### Case 2.1 – Chia sẻ Network giữa hai Project

**Vấn đề:**

Cần cho phép VM thuộc Project này sử dụng Network được tạo bởi Project khác.

Ví dụ:
- Project-A sở hữu Network.
- Project-B cần sử dụng Network của Project-A.

**Cơ chế:**

Neutron hỗ trợ RBAC (Role-Based Access Control), cho phép chia sẻ Network với Project khác.

**Hướng xử lý:**
1. Xác định Project sở hữu Network.
2. Kiểm tra quyền của tài khoản thực hiện.
3. Tạo RBAC Policy cho Project đích.
4. Đăng nhập bằng tài khoản thuộc Project đích.
5. Kiểm tra khả năng sử dụng Network.

**Lệnh tham khảo:**

```bash
openstack network rbac create \
  --type network \
  --target-project <PROJECT_B_ID> \
  --action access_as_shared \
  <NETWORK_ID>
```

**Kết luận:**

Chia sẻ Network giữa các Project có thể thực hiện thông qua Neutron RBAC. Việc thao tác được trên Horizon hay không phụ thuộc phiên bản giao diện và quyền tài khoản.

---

### Case 2.2 – Thay đổi Default Gateway của VM sang Gateway Firewall

**Vấn đề:**

Khi thay đổi Gateway của hệ thống từ Gateway cũ sang Gateway Firewall, VM vẫn sử dụng đường đi cũ hoặc không thể kết nối ra ngoài.

**Cơ chế:**

Đường đi của traffic phụ thuộc vào cấu hình định tuyến bên trong VM và hệ thống mạng OpenStack.

Cần phân biệt:
- IP Gateway: Địa chỉ IP của thiết bị định tuyến.
- MAC Gateway: Địa chỉ MAC mà VM phân giải ARP để gửi frame.
- Default Route: Tuyến mặc định trong hệ điều hành VM.

Việc thay đổi Gateway bên ngoài không đồng nghĩa với việc Default Route trong VM tự động thay đổi.

**Hướng kiểm tra:**

```bash
ip route
ip neigh
ip route get 8.8.8.8
```

Kiểm tra thêm:
- Gateway được cấp bởi DHCP.
- Router Interface của Neutron.
- Route trên Firewall.
- ARP và MAC Address của Gateway.
- Chính sách NAT và Firewall.

**Kết luận:**

Cần xác định Gateway thực tế mà VM đang sử dụng, đồng thời kiểm tra sự đồng bộ giữa Neutron, VM và Firewall.

---

### Case 2.3 – Kiểm tra cấu hình Provider Network và OVS

**Vấn đề:**

VM không thể giao tiếp với mạng vật lý dù đã tạo External Network và Router.

**Cơ chế:**

Provider Network kết nối mạng ảo OpenStack với hạ tầng mạng vật lý.

Các thành phần thường gặp:
- `br-int`: Bridge xử lý mạng tích hợp của Instance.
- `br-ex`: Bridge kết nối mạng bên ngoài.
- Physical NIC: Card mạng vật lý.
- `bridge_mappings`: Ánh xạ Physical Network với OVS Bridge.

**Hướng kiểm tra:**

```bash
ovs-vsctl show

cat /etc/neutron/plugins/ml2/openvswitch_agent.ini

ip link show
ip addr show
```

Ví dụ cấu hình:

```ini
[ovs]
bridge_mappings = provider:br-ex
```

**Kết luận:**

Provider Network phụ thuộc vào sự đồng bộ giữa Neutron, OVS và mạng vật lý. Chỉ tạo External Network trên Horizon chưa đủ để đảm bảo VM có thể truy cập mạng bên ngoài.

---

### Case 2.4 – VM không nhận được IP từ DHCP

**Vấn đề:**

Sau khi tạo VM và kết nối vào Network, máy ảo không nhận được địa chỉ IP hoặc không nhận đúng cấu hình Gateway.

**Nguyên nhân cần kiểm tra:**
- DHCP Service chưa hoạt động.
- DHCP Agent gặp sự cố.
- Subnet cấu hình sai DHCP hoặc IP Allocation Pool.
- DHCP Port hoặc Network gặp vấn đề.
- DHCP traffic bị ảnh hưởng bởi cấu hình mạng.

**Hướng xử lý:**
1. Kiểm tra Network và Subnet.
2. Kiểm tra DHCP được bật trên Subnet.
3. Kiểm tra DHCP Agent.
4. Kiểm tra Port của VM.
5. Kiểm tra Log của DHCP Agent.

**Lệnh kiểm tra:**

```bash
openstack subnet show <SUBNET_ID>
openstack network agent list
openstack port list --server <VM_ID>

systemctl status neutron-dhcp-agent
```

**Kết luận:**

VM không nhận được IP cần được kiểm tra từ DHCP Service, Subnet và Port. Không nên chỉ kiểm tra cấu hình bên trong hệ điều hành VM.

---

## 3. Cinder – Block Storage Service

Cinder chịu trách nhiệm quản lý Block Storage trong OpenStack, cung cấp Volume cho VM và hỗ trợ Snapshot, Backup, Extend và Retype.

### Case 3.1 – Tạo Volume bị lỗi

**Vấn đề:**

Khi tạo Volume trên Horizon hoặc CLI, Volume không chuyển sang trạng thái `available`, có thể chuyển sang `error` hoặc bị treo ở `creating`.

**Nguyên nhân cần kiểm tra:**
- Cinder Scheduler không tìm được Backend phù hợp.
- Backend không đủ dung lượng.
- Volume Type cấu hình sai.
- Backend chưa hoạt động.
- Cinder không kết nối được Storage Backend.
- Lỗi quyền truy cập hoặc CephX khi sử dụng Ceph RBD.

**Hướng xử lý:**
1. Kiểm tra trạng thái Volume.
2. Kiểm tra Cinder Services.
3. Kiểm tra Volume Type và Extra Specs.
4. Kiểm tra Backend.
5. Kiểm tra Log của Scheduler và Volume Service.
6. Nếu sử dụng Ceph, kiểm tra Cluster, Pool và CephX.

**Lệnh kiểm tra:**

```bash
openstack volume show <VOLUME_ID>
openstack volume service list
openstack volume type list --long
openstack volume backend pool list
ceph -s
```

**Log cần kiểm tra:**

```text
/var/log/cinder/cinder-api.log
/var/log/cinder/cinder-scheduler.log
/var/log/cinder/cinder-volume.log
```

**Kết luận:**

Cần xác định lỗi nằm ở Scheduler, Volume Service hay Storage Backend thay vì kết luận ngay là lỗi của Cinder.

---

### Case 3.2 – Sử dụng Volume Type để lựa chọn Storage Backend

**Vấn đề:**

Hệ thống có nhiều Backend nhưng cần cho phép người dùng lựa chọn nơi lưu trữ khi tạo Volume, ví dụ HDD, SSD, Ceph RBD hoặc LVM.

**Cơ chế:**

Cinder hỗ trợ nhiều Backend thông qua cấu hình `enabled_backends`.

Volume Type và Extra Specs được sử dụng để xác định Backend phù hợp.

**Hướng xử lý:**
1. Khai báo Backend trong `cinder.conf`.
2. Tạo Volume Type.
3. Gán `volume_backend_name` vào Extra Specs.
4. Tạo Volume với Volume Type tương ứng.

**Ví dụ:**

```bash
openstack volume type create lab-hdd

openstack volume type set lab-hdd \
  --property volume_backend_name=HDD_BACKEND

openstack volume type create lab-ssd

openstack volume type set lab-ssd \
  --property volume_backend_name=SSD_BACKEND
```

Tạo Volume:

```bash
openstack volume create \
  --size 20 \
  --type lab-ssd \
  test-volume
```

**Kết luận:**

Chỉ tạo Volume Type không có nghĩa là đã có Storage Backend tương ứng. Backend phải được cấu hình và được Scheduler nhận diện.

---

### Case 3.3 – Volume Type có vai trò gì khi tạo VM?

**Vấn đề:**

Đã tạo nhiều Volume Type nhưng khi tạo VM chưa rõ có cần lựa chọn Volume Type hay không.

**Cơ chế:**

Volume Type được sử dụng để xác định chính sách lưu trữ cho Volume, chẳng hạn Backend HDD hoặc SSD.

Khi tạo VM:
- Boot from Image: Có thể sử dụng Volume Type nếu chọn tạo ổ đĩa từ Cinder.
- Boot from Volume: Sử dụng Volume đã được tạo trước đó.
- Nếu tạo VM sử dụng Ephemeral Disk thì Volume Type của Cinder không áp dụng cho ổ đĩa đó.

**Hướng xử lý:**
1. Tạo Volume Type tương ứng với Backend.
2. Tạo Volume với Volume Type mong muốn.
3. Sử dụng Volume đó làm Boot Source khi tạo VM.
4. Kiểm tra Volume được gắn vào Instance.

**Lệnh tham khảo:**

```bash
openstack volume create \
  --size 20 \
  --type lab-ssd \
  vm-root-volume
```

Sau đó tạo VM từ Volume:

```bash
openstack server create \
  --flavor <FLAVOR_ID> \
  --network <NETWORK_ID> \
  --volume <VOLUME_ID> \
  <VM_NAME>
```

**Kết luận:**

Volume Type không phải điều kiện bắt buộc để tạo VM. Nó được sử dụng khi cần lựa chọn chính sách lưu trữ cho Volume do Cinder quản lý.

---

### Case 3.4 – Thay đổi Volume Type (Retype)

**Vấn đề:**

Sau khi tạo Volume, người quản trị muốn chuyển Volume từ một loại Storage sang loại khác, ví dụ HDD sang SSD.

**Cơ chế:**

Cinder hỗ trợ Retype để thay đổi Volume Type của Volume đã tồn tại.

Khả năng thực hiện phụ thuộc:
- Backend hiện tại và Backend đích.
- Khả năng hỗ trợ Retype của Driver.
- Migration Policy.
- Trạng thái Volume.
- Các ràng buộc về Snapshot, Encryption và Multiattach.

**Hướng xử lý:**
1. Kiểm tra Volume Type hiện tại.
2. Kiểm tra Backend đích.
3. Kiểm tra trạng thái Volume.
4. Kiểm tra Snapshot và các ràng buộc liên quan.
5. Thực hiện Retype nếu đáp ứng điều kiện.

**Lệnh tham khảo:**

```bash
openstack volume set \
  --type <NEW_VOLUME_TYPE> \
  <VOLUME_ID>
```

**Lưu ý:**

Retype không phải lúc nào cũng đồng nghĩa với việc di chuyển dữ liệu sang thiết bị lưu trữ khác.

Nếu hai Volume Type cùng trỏ đến một Backend, thao tác có thể chỉ thay đổi chính sách hoặc metadata. Nếu cần chuyển dữ liệu sang Backend khác, Cinder có thể cần thực hiện Migration.

Đối với Volume có Snapshot, cần kiểm tra giới hạn của phiên bản Cinder và Backend Driver. Không nên mặc định mọi trường hợp có Snapshot đều bị cấm Retype.

**Kết luận:**

Cần phân biệt giữa thay đổi Volume Type và thực sự di chuyển dữ liệu giữa các Backend.

---

### Case 3.5 – Phân biệt Snapshot và Backup

**Vấn đề:**

Cần xác định nên sử dụng Snapshot hay Backup khi quản lý dữ liệu Volume.

**Cơ chế:**

| Tiêu chí | Snapshot | Backup |
|---|---|---|
| Mục đích | Lưu trạng thái Volume tại một thời điểm | Sao lưu dữ liệu để khôi phục |
| Cơ chế | Thường phụ thuộc Backend | Cinder Backup Service |
| Khôi phục | Tạo hoặc khôi phục Volume từ Snapshot | Restore dữ liệu từ Backup |
| Phạm vi | Gắn với Volume và Backend | Có thể sử dụng Backup Backend riêng |
| Sử dụng | Khôi phục nhanh, tạo bản sao | Bảo vệ dữ liệu và khôi phục |

**Hướng xử lý:**

Kiểm tra Snapshot:

```bash
openstack volume snapshot list
```

Kiểm tra Backup:

```bash
openstack volume backup list
```

Tạo Snapshot:

```bash
openstack volume snapshot create \
  --volume <VOLUME_ID> \
  snapshot-test
```

Tạo Backup:

```bash
openstack volume backup create \
  <VOLUME_ID> \
  --name backup-test
```

**Kết luận:**

Snapshot và Backup không thay thế hoàn toàn cho nhau. Snapshot thường phục vụ khôi phục nhanh, còn Backup hướng tới việc bảo vệ dữ liệu và khôi phục từ bản sao lưu.

Không nên xem Snapshot là bản Backup độc lập nếu nó vẫn phụ thuộc vào cùng Backend lưu trữ với Volume gốc.

---

### Case 3.6 – Mở rộng dung lượng Volume (Extend Volume)

**Vấn đề:**

Sau khi tạo Volume, dung lượng lưu trữ không còn đủ và cần mở rộng dung lượng mà không phải tạo Volume mới.

**Cơ chế:**

Cinder hỗ trợ Extend Volume để tăng dung lượng của Volume hiện có.

Khả năng thực hiện phụ thuộc vào:
- Backend Storage có hỗ trợ Extend hay không.
- Trạng thái Volume.
- Volume có đang được sử dụng hay không.
- Các giới hạn của Backend Driver.

**Hướng xử lý:**
1. Kiểm tra dung lượng và trạng thái Volume.
2. Kiểm tra khả năng hỗ trợ Extend của Backend.
3. Thực hiện tăng dung lượng Volume.
4. Kiểm tra lại dung lượng trên OpenStack.
5. Nếu Volume đang được gắn vào VM, thực hiện mở rộng Partition và Filesystem bên trong hệ điều hành nếu cần.

**Lệnh tham khảo:**

```bash
openstack volume set \
  --size 50 \
  <VOLUME_ID>
```

Kiểm tra:

```bash
openstack volume show <VOLUME_ID>
```

Bên trong Linux VM:

```bash
lsblk
df -h
```

**Kết luận:**

Extend Volume chỉ mở rộng dung lượng Block Device ở lớp Storage. Hệ điều hành VM có thể cần thực hiện thêm thao tác mở rộng Partition và Filesystem để sử dụng toàn bộ dung lượng mới.

---

### Case 3.7 – Giới hạn Disk I/O cho VM sử dụng Volume

**Vấn đề:**

Cần giới hạn tốc độ đọc/ghi dữ liệu của VM nhằm kiểm soát mức sử dụng tài nguyên lưu trữ.

**Cơ chế:**

Nova và Hypervisor có thể thực hiện giới hạn I/O trên thiết bị Block được gắn vào VM.

Một số tham số:
- `quota:disk_read_bytes_sec`
- `quota:disk_write_bytes_sec`
- `quota:disk_read_iops_sec`
- `quota:disk_write_iops_sec`

**Hướng xử lý:**
1. Xác định VM đang sử dụng loại Disk nào.
2. Xác định giới hạn được cấu hình ở Flavor hay Backend.
3. Kiểm tra khả năng hỗ trợ của Compute Driver.
4. Cấu hình giới hạn.
5. Sử dụng công cụ benchmark để kiểm tra.

**Kết luận:**

Giới hạn I/O ở cấp VM không đồng nghĩa với việc giới hạn trực tiếp hiệu năng vật lý của từng ổ đĩa trong Storage Backend.

---

## 4. Glance – Image Service

Glance chịu trách nhiệm quản lý Image của máy ảo, bao gồm lưu trữ, đăng ký, tìm kiếm và cung cấp Image cho Nova khi tạo Instance.

### Case 4.1 – Glance không kết nối được Ceph RBD

**Vấn đề:**

Khi cấu hình Glance sử dụng Ceph RBD làm Storage Backend, Glance API không thể kết nối đến Ceph Cluster.

Một số lỗi từng gặp:

```text
RADOS I/O error
Error connecting to the cluster
RADOS permission denied
```

**Nguyên nhân cần kiểm tra:**
- Glance không đọc được `ceph.conf`.
- Thiếu hoặc sai CephX Keyring.
- CephX User không có quyền trên Pool.
- Sai tên Pool.
- Network giữa Glance và Ceph không thông.
- Cấu hình RBD Backend trong `glance-api.conf` không chính xác.

**Hướng xử lý:**

1. Kiểm tra Ceph Cluster.

```bash
ceph -s
ceph osd pool ls
```

2. Kiểm tra cấu hình Glance.

```bash
grep -E 'enabled_backends|default_backend|rbd_store' \
  /etc/glance/glance-api.conf
```

3. Kiểm tra CephX User.

```bash
ceph auth get client.glance
```

4. Kiểm tra quyền truy cập Pool.
5. Kiểm tra Keyring và quyền đọc file.
6. Kiểm tra Log Glance API.

```bash
tail -f /var/log/glance/glance-api.log
```

**Kết luận:**

Glance sử dụng librados và librbd để kết nối Ceph RBD. Khi xảy ra lỗi, cần kiểm tra kết nối mạng, cấu hình Ceph và quyền CephX.

---

## 5. Keystone – Identity Service

Keystone quản lý xác thực và phân quyền trong OpenStack.

### Case 5.1 – Phân quyền User theo Project

**Vấn đề:**

Cần tạo nhiều Project độc lập và phân quyền người dùng chỉ được truy cập vào Project được chỉ định.

Ví dụ:

| User | Project |
|---|---|
| huy | Project-A |
| huymq | Project-B |

**Cơ chế:**

Keystone quản lý:
- User: Tài khoản người dùng.
- Project: Không gian tài nguyên.
- Role: Quyền hạn được cấp cho User trong Project.

Một User có thể tham gia nhiều Project với các Role khác nhau.

**Hướng xử lý:**
1. Tạo Project.
2. Tạo User.
3. Tạo Role nếu cần.
4. Gán User vào Project với Role tương ứng.
5. Đăng nhập bằng từng User để kiểm tra phạm vi quyền.

**Lệnh tham khảo:**

```bash
openstack project list
openstack user list
openstack role list

openstack role add \
  --user <USER_ID> \
  --project <PROJECT_ID> \
  member
```

Kiểm tra:

```bash
openstack role assignment list \
  --user <USER_ID> \
  --project <PROJECT_ID>
```

**Kết luận:**

Keystone giúp phân tách tài nguyên và quyền truy cập giữa các Project. Việc phân quyền đúng giúp hạn chế người dùng thao tác ngoài phạm vi được cấp.

---

## 6. General Troubleshooting

Khi xử lý sự cố OpenStack, nên thực hiện theo trình tự:

1. Xác định dịch vụ liên quan đến sự cố.
2. Kiểm tra trạng thái tài nguyên trên Horizon hoặc CLI.
3. Kiểm tra trạng thái Service và Agent.
4. Kiểm tra cấu hình liên quan.
5. Kiểm tra Log để xác định lỗi cụ thể.
6. Đối chiếu lỗi với tài liệu chính thức.
7. Thực hiện khắc phục.
8. Kiểm tra lại trạng thái sau khi xử lý.

**Một số lệnh kiểm tra tổng quan:**

```bash
openstack service list
openstack compute service list
openstack network agent list
openstack volume service list
openstack hypervisor list
```

---

## 7. References – Tài liệu tham khảo

Các tài liệu chính thức được sử dụng để tham khảo và đối chiếu:

1. **Nova – Compute:** https://docs.openstack.org/nova/latest/
2. **Neutron – Networking:** https://docs.openstack.org/neutron/latest/
3. **Cinder – Block Storage:**
   - https://docs.openstack.org/cinder/latest/
   - https://docs.openstack.org/api-ref/block-storage/v3/
4. **Glance – Image Service:** https://docs.openstack.org/glance/latest/
5. **Keystone – Identity:** https://docs.openstack.org/keystone/latest/
6. **Ceph – OpenStack Integration:** https://docs.ceph.com/en/latest/rbd/rbd-openstack/

**Lưu ý:** Tham khảo tài liệu theo phiên bản OpenStack và Ceph đang triển khai để đảm bảo tính tương thích.

---

**Ghi chú:** Các ví dụ lệnh trong tài liệu mang tính tham khảo. Cần đối chiếu với phiên bản OpenStack, quyền tài khoản và cấu hình thực tế trước khi áp dụng trên môi trường Production.
