## 1. Поиск нового устройства  

```bash
lsblk
df -Th
```

## 2. Создание ФС и точки монтирования
```bash
sudo mkfs.ext4 /dev/sdb
sudo mkdir -p /opt/application
```

## 3. Настройка постоянного монтирования (/etc/fstab)
Узнаем UUID:
```bash
sudo blkid /dev/sdb
```
Добавляем строку в `/etc/fstab`:
`UUID=&lt;ваш_UUID&gt; /opt/application ext4 defaults 0 2`

## 4. Применение и проверка
```bash
sudo mount -a
df -Th
```