# SISTEMA ANEL CLIMÁTICO DO ARAGUAIA — RELEASE V2.1 (NODE / BUNKER_CORE)
*Fonte recuperada na varredura do Drive registrada no caderno*

## 1. Diretriz de Arquitetura e Isolamento
- **Ambiente de Implantação:** Exclusivo para o computador **NODE (`BUNKER_CORE`)**.
- **Preservação do MAQ01:** O sistema legado na porta `8090` permanece intacto. O script `sync_cams_maq01.py` opera em modo somente-leitura copiando apenas snapshots `.jpg` para o Google Drive.

## 2. Instalação no NODE
1. Extraia `ACA_RELEASE_v2.1_NODE.zip` no diretório de implantação do NODE.
2. Instale as dependências científicas:
   `pip install numpy xarray h5netcdf s3fs requests`
3. Inicie o serviço na porta `8090`:
   - **Windows:** Duplo clique em `INICIAR_ANEL_CLIMATICO_V2.bat`
   - **Linux:** `python3 engine_v2.py 8090`

## 3. Ferramentas Incluídas
- `engine_v2.py`: Servidor REST e motor GOES-19 com filtro espacial anti-bigorna (`grad >= 2.5 °C/px`).
- `stations_config.json`: Vértices GPS verificados da <PROPRIEDADE_RURAL_ALVO> (Sede, Pomar Central, Talhão Laranjal) e anel de 9 municípios.
- `cameras_config.json` & `sync_cams_maq01.py`: Ponte segura de CFTV via Google Drive sem exposição de portas LAN/WAN.
- `auditoria_historica.py`: Consolidador de acertos, falsos positivos e eventos Ground Truth gravados em `../logs/`.
