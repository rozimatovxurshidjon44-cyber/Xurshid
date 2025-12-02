## pinbar_killer_tezjavob.py  ← shu nomda saqla, darrov javob beradi!
import MetaTrader5 as mt5
import time
import requests
from datetime import datetime

TOKEN = "7777126963:AAE_jSXnfE99YrfMGIR1GnmjJ3Uwm2FW4ic"
CHAT_ID = "6895168287"
offset = 0   # ← bu qator muhim!

def tg(text):
    try:
        requests.get(f"https://api.telegram.org/bot{TOKEN}/sendMessage",
                     params={"chat_id": CHAT_ID, "text": text}, timeout=10)
    except:
        pass

# MT5 ulanish
if not mt5.initialize():
    tg("MT5 ulanmadi!")
    exit()
if not mt5.login(10008317558, "U-S1SiFz", "MetaQuotes-Demo"):
    tg("Login bo‘lmadi!")
    exit()

tg(f"TEZ JAVOB VERSIYASI ISHGA TUSHDI!\n{datetime.now().strftime('%H:%M')}\nEndi har soniyada javob beraman!")

# Tez javob funksiyasi
def javob_ber():
    global offset
    try:
        url = f"https://api.telegram.org/bot{TOKEN}/getUpdates?offset={offset}&timeout=1"
        res = requests.get(url, timeout=5).json()
        if res["ok"]:
            for update in res["result"]:
                offset = update["update_id"] + 1
                if "message" in update and "text" in update["message"]:
                    msg = update["message"]["text"].lower()
                    pos = mt5.positions_total()
                    tg(f"Bot ishlayapti! 💪\nVaqt: {datetime.now().strftime('%H:%M:%S')}\nOchiq pozitsiyalar: {pos} ta\nPinbar qidirayapman...")
    except:
        pass

# Asosiy sikl
symbols = ["XAUUSD", "EURUSD", "GBPUSD"]

while True:
    javob_ber()          # har 1-2 soniyada tekshiradi
    time.sleep(1)

    # Pinbar qidirish qismi (oldingi kod bilan bir xil, faqat qisqartirdim)
    for sym in symbols:
        try:
            if mt5.positions_get(symbol=sym):
                continue
            bars = mt5.copy_rates_from_pos(sym, mt5.TIMEFRAME_M5, 0, 60)
            if bars is None or len(bars) < 55:
                continue

            last = bars[-1]
            prev = bars[-55:]
            o, h, l, c = last['open'], last['high'], last['low'], last['close']
            body = abs(o - c)
            upper = h - max(o, c)
            lower = min(o, c) - l
            ema55 = sum(prev['close']) / 55

            if (lower > 2*body and upper < body and c > o and c > ema55) or \
               (upper > 2*body and lower < body and c < o and c < ema55):

                direction = "BUY" if c > o else "SELL"
                lot = 0.10
                sl = 300 if "XAU" in sym else 50
                tp = sl * 3
                price = mt5.symbol_info_tick(sym).ask if direction=="BUY" else mt5.symbol_info_tick(sym).bid

                req = {
                    "action": mt5.TRADE_ACTION_DEAL, "symbol": sym, "volume": lot,
                    "type": mt5.ORDER_TYPE_BUY if direction=="BUY" else mt5.ORDER_TYPE_SELL,
                    "price": price, "sl": price - sl*0.0001 if direction=="BUY" else price + sl*0.0001,
                    "tp": price + tp*0.0001 if direction=="BUY" else price - tp*0.0001,
                    "deviation": 20, "type_filling": mt5.ORDER_FILLING_FOK,
                    "comment": "PinbarKiller"
                }
                r = mt5.order_send(req)
                if r.retcode == 10009:
                    tg(f"SIGNAL!\n{sym} → {direction}\nLot 0.10 | SL {sl} | TP {tp}\n{datetime.now().strftime('%H:%M:%S')}")

            time.sleep(300)
        except:
            continue Xurshid
bot
