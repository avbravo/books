# IP VIRTUAES

# Agregar una IP virtual en la interfaz loopback (útil para pruebas locales de clúster)
sudo ip addr add 127.0.0.2/8 dev lo
sudo ip addr add 127.0.0.3/8 dev lo

# O agregar una IP secundaria en tu interfaz de red (ej. enp3s0 o wlan0)
sudo ip addr add 192.168.1.150/24 dev enp3s0

# Verificar las IPs asignadas
ip -br addr show