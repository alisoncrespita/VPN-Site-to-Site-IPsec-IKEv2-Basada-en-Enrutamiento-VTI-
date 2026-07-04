# VPN-Site-to-Site-IPsec-IKEv2-Basada-en-Enrutamiento-VTI-
========================================================================
ALISON CAINES (MATRÍCULA 20241113) - ITLA
LABORATORIO: VPN SITE-TO-SITE IKEv2 BASADA EN ENRUTAMIENTO (SVTI)
========================================================================

------------------------------------------------------------------------
1. CONFIGURACIÓN DE NODOS TERMINALES (VPCS)
------------------------------------------------------------------------

PC1:
ip 10.11.13.2 255.255.255.128 10.11.13.1
save

PC2:
ip 10.11.13.130 255.255.255.128 10.11.13.129
save


------------------------------------------------------------------------
2. CONFIGURACIÓN EN ROUTER R2 (PEER 1 - SITIO 1)
------------------------------------------------------------------------
configure terminal

# Configuración de Interfaces Físicas
interface FastEthernet0/0
 ip address 192.168.12.2 255.255.255.0
 no shutdown

interface GigabitEthernet1/0
 ip address 10.11.13.1 255.255.255.128
 no shutdown
exit

# Enrutamiento hacia el ISP Core
ip route 0.0.0.0 0.0.0.0 192.168.12.1

# Fase 1: Propuesta y Política Criptográfica IKEv2
crypto ikev2 proposal IKEV2_PROP 
 encryption aes-cbc-256
 integrity sha256
 group 14

crypto ikev2 policy IKEV2_POL
 proposal IKEV2_PROP

# Intercambio de Claves (Keyring) y Perfil de Identidad
crypto ikev2 keyring VPN_KEYRING
 peer R3_PEER
  address 192.168.13.3
  pre-shared-key cisco123

crypto ikev2 profile IKEV2_PROFILE
 match identity remote address 192.168.13.3 255.255.255.255
 identity local address 192.168.12.2
 authentication remote pre-share
 authentication local pre-share
 keyring local VPN_KEYRING

# Fase 2: Conjunto de Transformación y Perfil IPsec (VTI)
crypto ipsec transform-set TS_ESP esp-aes 256 esp-sha256-hmac 
 mode tunnel

crypto ipsec profile IPSEC_PROFILE
 set transform-set TS_ESP
 set ikev2-profile IKEV2_PROFILE

# Creación de la Interfaz Virtual de Túnel (VTI)
interface Tunnel0
 ip address 10.23.23.1 255.255.255.252
 tunnel source FastEthernet0/0
 tunnel destination 192.168.13.3
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile IPSEC_PROFILE
 no shutdown
exit

# Enrutamiento de Tráfico Protegido a través de Tunnel0
ip route 10.11.13.128 255.255.255.128 Tunnel0
end
write memory


------------------------------------------------------------------------
3. CONFIGURACIÓN EN ROUTER R3 (PEER 2 - SITIO 2)
------------------------------------------------------------------------
configure terminal

# Configuración de Interfaces Físicas
interface FastEthernet0/0
 ip address 192.168.13.3 255.255.255.0
 no shutdown

interface GigabitEthernet1/0
 ip address 10.11.13.129 255.255.255.128
 no shutdown
exit

# Enrutamiento hacia el ISP Core
ip route 0.0.0.0 0.0.0.0 192.168.13.1

# Fase 1: Propuesta y Política Criptográfica IKEv2
crypto ikev2 proposal IKEV2_PROP 
 encryption aes-cbc-256
 integrity sha256
 group 14

crypto ikev2 policy IKEV2_POL
 proposal IKEV2_PROP

# Intercambio de Claves (Keyring) y Perfil de Identidad
crypto ikev2 keyring VPN_KEYRING
 peer R2_PEER
  address 192.168.12.2
  pre-shared-key cisco123

crypto ikev2 profile IKEV2_PROFILE
 match identity remote address 192.168.12.2 255.255.255.255
 identity local address 192.168.13.3
 authentication remote pre-share
 authentication local pre-share
 keyring local VPN_KEYRING

# Fase 2: Conjunto de Transformación y Perfil IPsec (VTI)
crypto ipsec transform-set TS_ESP esp-aes 256 esp-sha256-hmac 
 mode tunnel

crypto ipsec profile IPSEC_PROFILE
 set transform-set TS_ESP
 set ikev2-profile IKEV2_PROFILE

# Creación de la Interfaz Virtual de Túnel (VTI)
interface Tunnel0
 ip address 10.23.23.2 255.255.255.252
 tunnel source FastEthernet0/0
 tunnel destination 192.168.12.2
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile IPSEC_PROFILE
 no shutdown
exit

# Enrutamiento de Tráfico Protegido a través de Tunnel0
ip route 10.11.13.0 255.255.255.127 Tunnel0
end
write memory


------------------------------------------------------------------------
4. COMANDOS DE AUDITORÍA Y VERIFICACIÓN DE INGENIERÍA
------------------------------------------------------------------------
show clock
show ip interface brief
show interface tunnel0
show crypto ikev2 sa
show crypto ipsec sa
show ip route
