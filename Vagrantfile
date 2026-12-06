# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.define "ubuntu-jammy" do |srv|
    # Базовый образ
    srv.vm.box = "ubuntu/jammy64"

    # VM 1024 МБ RAM, 2 CPU
    srv.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus   = 2
      vb.name   = "ubuntu-jammy-vm"
      vb.customize ['modifyvm', :id, '--audio', 'none']
    end

    # Синхронизация папок
    srv.vm.synced_folder "./", "/vagrant"

    # Два диска по 1 ГБ
    srv.vm.disk :disk, size: "1GB", name: "disk1"
    srv.vm.disk :disk, size: "1GB", name: "disk2"

    # Проброс порта: с 80 на порт 8080
    srv.vm.network(:forwarded_port,
                   guest: 80,
                   host: 8080,
                   host_ip: "127.0.0.1")

    # Provisioning: форматирование, монтирование, fstab
    srv.vm.provision "shell", inline: <<-SHELL
      # Форматирование дисков в ext4
      mkfs.ext4 -F /dev/sdc
      mkfs.ext4 -F /dev/sdd

      # Создание точек монтирования
      mkdir -p /mnt/disk1
      mkdir -p /mnt/disk2

      # Монтирование дисков
      mount /dev/sdc /mnt/disk1
      mount /dev/sdd /mnt/disk2

      # Записи в /etc/fstab для автомонтирования при загрузке
      echo "/dev/sdc  /mnt/disk1  ext4  defaults  0  2" >> /etc/fstab
      echo "/dev/sdd  /mnt/disk2  ext4  defaults  0  2" >> /etc/fstab
    SHELL
  end
end