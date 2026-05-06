import yfinance as yf
import pandas as pd

# ---------------- TREND ----------------
def get_trend(data):
    highs = data['High'].tail(5)
    lows = data['Low'].tail(5)

    if highs.is_monotonic_increasing and lows.is_monotonic_increasing:
        return "BULLISH"
    elif highs.is_monotonic_decreasing and lows.is_monotonic_decreasing:
        return "BEARISH"
    else:
        return "RANGING"

# ---------------- ZONES ----------------
def get_zones(data):
    support = data['Low'].tail(20).min()
    resistance = data['High'].tail(20).max()
    current_price = data['Close'].iloc[-1]

    return support, resistance, current_price

# ---------------- LIQUIDITY + BOS ----------------
def check_liquidity_bos(data):
    last_candles = data.tail(3)

    prev_low = data['Low'].iloc[-4]
    prev_high = data['High'].iloc[-4]

    current_low = last_candles['Low'].iloc[-1]
    current_high = last_candles['High'].iloc[-1]
    current_close = last_candles['Close'].iloc[-1]
    prev_close = last_candles['Close'].iloc[-2]

    # BUY: sweep low then push up
    liquidity_sweep_buy = current_low < prev_low
    bos_buy = current_close > prev_close

    # SELL: sweep high then drop
    liquidity_sweep_sell = current_high > prev_high
    bos_sell = current_close < prev_close

    return liquidity_sweep_buy, bos_buy, liquidity_sweep_sell, bos_sell

# ---------------- FINAL SIGNAL ----------------
def get_signal():
    data = yf.download("BTC-USD", interval="5m", period="1d")

    trend = get_trend(data)
    support, resistance, price = get_zones(data)

    near_support = abs(price - support) / price < 0.002
    near_resistance = abs(price - resistance) / price < 0.002

    sweep_buy, bos_buy, sweep_sell, bos_sell = check_liquidity_bos(data)

    # BUY ENTRY
    if trend == "BULLISH" and near_support and sweep_buy and bos_buy:
        return {
            "signal": "BUY",
            "entry": price,
            "tp": price * 1.02,
            "sl": price * 0.99
        }

    # SELL ENTRY
    elif trend == "BEARISH" and near_resistance and sweep_sell and bos_sell:
        return {
            "signal": "SELL",
            "entry": price,
            "tp": price * 0.98,
            "sl": price * 1.01
        }

    # WAIT
    else:
        return {
            "signal": "WAIT",
            "message": "No confirmation yet"
        }
