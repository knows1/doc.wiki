gcloud compute --project=knows- networks create auto-mode-network --subnet-mode=auto

gcloud compute --project=knows- firewall-rules create auto-mode-network-allow-icmp --description="Allows ICMP connections from any source to any instance on the network." --direction=INGRESS --priority=----- --network=auto-mode-network --action=ALLOW --rules=icmp --source-ranges=-.-.-.-/-

gcloud compute --project=knows- firewall-rules create auto-mode-network-allow-internal --description="Allows connections from any source in the network IP range to any instance on the network using all protocols." --direction=INGRESS --priority=----- --network=auto-mode-network --action=ALLOW --rules=all --source-ranges=--.---.-.-/-

gcloud compute --project=knows- firewall-rules create auto-mode-network-allow-rdp --description="Allows RDP connections from any source to any instance on the network using port ----." --direction=INGRESS --priority=----- --network=auto-mode-network --action=ALLOW --rules=tcp:---- --source-ranges=-.-.-.-/-

gcloud compute --project=knows- firewall-rules create auto-mode-network-allow-ssh --description="Allows TCP connections from any source to any instance on the network using port --." --direction=INGRESS --priority=----- --network=auto-mode-network --action=ALLOW --rules=tcp:-- --source-ranges=-.-.-.-/-