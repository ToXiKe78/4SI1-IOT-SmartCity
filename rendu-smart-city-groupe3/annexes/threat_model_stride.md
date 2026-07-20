# Threat model STRIDE

## Spoofing
- Risque : Usurpation caméra/gateway par absence de certificat client
- Mesures : mTLS appareil, inventaire certificats, rotation

## Tampering
- Risque : Modification de messages MQTT ou commandes API
- Mesures : TLS, ACL par topic, signatures applicatives, RBAC

## Repudiation
- Risque : Actions opérateur non traçables sur alertes et caméras
- Mesures : Journaux immuables, horodatage, corrélation SIEM

## Information Disclosure
- Risque : Fuite flux vidéo, endpoints APK, secrets embarqués
- Mesures : Chiffrement transport/repos, Keystore, segmentation

## Denial of Service
- Risque : Saturation broker/API ou caméra exposée
- Mesures : Rate limit, quotas, réseau dédié, anti-DDoS, supervision

## Elevation of Privilege
- Risque : Chaîne access bypass + command injection firmware
- Mesures : Patch firmware, moindre privilège, durcissement services
