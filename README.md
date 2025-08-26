# NF Obras — Sistema de Análise de Notas Fiscais de Obras

Este projeto é uma aplicação **web com inteligência artificial** para análise de **Notas Fiscais Eletrônicas (NFe)** de obras e licitações.  
O sistema permite que usuários façam upload de **XML, PDFs (com ou sem XML)** ou **imagens (JPG/PNG)** de DANFEs, e retorna automaticamente:

- Extração de **dados principais** (emitente, destinatário, chave de acesso, data, valor total).  
- Detecção e listagem de **itens da nota** (descrição, quantidade, valor unitário e total).  
- Geração de relatórios em **Excel (.xlsx)**, **PDF** e **JSON**.  
- Insights automáticos sobre a qualidade da leitura e validação (ex.: confiança do OCR, detecção de QR Code, etc.).

## Principais Recursos
- 📂 **Upload em lote** de arquivos (vários de uma vez).  
- 🔎 **OCR híbrido** (PaddleOCR + Tesseract) para leitura robusta de DANFEs escaneadas.  
- 📑 **Fallback OCR raster para PDF** sem XML incorporado.  
- 🔐 **API JSON** com autenticação via chave (`X-API-Key`).  
- 📊 **Relatórios organizados** (Excel com abas *Nota*, *Itens* e *Resumo*; PDF com logo da empresa no cabeçalho).  
- 💡 **Insights inteligentes** (chave detectada, confiança baixa, ausência de itens, etc.).

## Como Rodar
```bash
git clone ...
cd nf_obras_site_v4
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:create_app --factory --reload
