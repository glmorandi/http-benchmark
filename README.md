
# Comparação de Desempenho entre HTTP/1.1 e HTTP/3 (QUIC)

  

Este projeto tem como objetivo avaliar o desempenho dos protocolos **HTTP/1.1** e **HTTP/3**, com foco na análise de **transferência de arquivos** e na **multiplexação** em ambiente controlado. Para isso, foram construídos dois servidores independentes, cada um configurado para operar exclusivamente com um dos protocolos estudados. Cada servidor disponibiliza três arquivos de tamanhos distintos — **1 KB**, **1 MB** e **1 GB** — utilizados como base para os experimentos.

  

  

## 🏗️ Arquitetura do Ambiente


-  **server_http11** → Nginx configurado para operar com HTTP/1.1.

-  **server_http3** → Caddy configurado para operar com HTTP/3.

  

Os serviços são orquestrados via **Docker Compose**.

  

 

  

## 🧪 Execução dos Testes

  

### Subir o ambiente

  

```bash
docker-compose  up  -d
```

### Resultado esperado

```bash
bench-client-http1-1kb  | starting benchmark...
bench-client-http1-1kb  | spawning thread #0: 10 total client(s). 10000 total requests
...
bench-client-http1-1kb  | finished in 458.51ms, 21809.92 req/s, 26.58MB/s
bench-client-http1-1kb  | requests: 10000 total, 10000 started, 10000 done, 10000 succeeded, 0 failed, 0 errored, 0 timeout
bench-client-http1-1kb  | status codes: 10000 2xx, 0 3xx, 0 4xx, 0 5xx
bench-client-http1-1kb  | traffic: 12.19MB (12779950) total, 1.94MB (2029950) headers (space savings 0.00%), 9.77MB (10240000) data
...
```
