import requests
import json
import os

TELEGRAM_TOKEN = "8641309708:AAHgk1BGp3b7gLQtXZCFDcy9d0Lenbc0up0"
CHAT_ID = "7865343164"

TARGET_MODEL = "iphone 18 pro"
REQUIRED_SPECS = ["256", "cherry", "bordo", "bordô", "cereja"]
PRECO_MINIMO = 7500.00
PRECO_MAXIMO = 8500.00

SEEN_FILE = "itens_notificados.json"

def carregar_itens_vistos():
    if os.path.exists(SEEN_FILE):
        try:
            with open(SEEN_FILE, "r", encoding="utf-8") as f:
                return set(json.load(f))
        except Exception:
            return set()
    return set()

def salvar_itens_vistos(vistos):
    with open(SEEN_FILE, "w", encoding="utf-8") as f:
        json.dump(list(vistos), f)

def enviar_alerta(titulo, preco, link):
    mensagem = (
        f"🎯 *IPHONE 18 PRO ENCONTRADO!*\n\n"
        f"📱 *Anúncio:* {titulo}\n"
        f"💰 *Preço:* R$ {preco:,.2f}\n"
        f"🔗 [Acessar Oferta]({link})"
    )
    url = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/sendMessage"
    payload = {
        "chat_id": CHAT_ID,
        "text": mensagem,
        "parse_mode": "Markdown"
    }
    requests.post(url, json=payload)

def monitorar():
    itens_vistos = carregar_itens_vistos()
    novos_vistos = set(itens_vistos)

    query = "iPhone 18 Pro 256GB"
    url = f"https://api.mercadolivre.com/sites/MLB/search?q={query.replace(' ', '%20')}&price={PRECO_MINIMO}-{PRECO_MAXIMO}"
    
    headers = {"User-Agent": "Mozilla/5.0"}
    res = requests.get(url, headers=headers)
    
    if res.status_code == 200:
        dados = res.json()
        for item in dados.get("results", []):
            item_id = item.get("id")
            titulo = item.get("title", "").lower()
            preco = float(item.get("price", 0.0))
            permalink = item.get("permalink", "")
            
            if TARGET_MODEL in titulo and any(spec in titulo for spec in REQUIRED_SPECS):
                if PRECO_MINIMO <= preco <= PRECO_MAXIMO and item_id not in itens_vistos:
                    enviar_alerta(item.get("title"), preco, permalink)
                    novos_vistos.add(item_id)
                    
    salvar_itens_vistos(novos_vistos)

if __name__ == "__main__":
    monitorar()
