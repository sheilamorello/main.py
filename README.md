import os
import requests

TELEGRAM_TOKEN = os.environ["TELEGRAM_TOKEN"]
CHAT_ID = os.environ["TELEGRAM_CHAT_ID"]

mensagem = (
    "🍒 Radar iPhone Cereja está vivo!\n\n"
    "GitHub Actions e Telegram estão conversando.\n"
    "Agora só falta ensinar esse bonito a caçar promoção. 😂"
)

url = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/sendMessage"

resposta = requests.post(
    url,
    json={
        "chat_id": CHAT_ID,
        "text": mensagem
    },
    timeout=20
)

print("Status Telegram:", resposta.status_code)
print(resposta.text)

resposta.raise_for_status()
