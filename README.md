# my-website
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

# ---------------- SIGNAL ----------------
def get_signal():
    data = yf.download("BTC-USD", interval="5m", period="1d")

    trend = get_trend(data)
    support, resistance, price = get_zones(data)

    # Check if price is near zones
    near_support = abs(price - support) / price < 0.002
    near_resistance = abs(price - resistance) / price < 0.002

    if trend == "BULLISH" and near_support:
        return {
            "trend": trend,
            "zone": "SUPPORT",
            "message": "Wait for BUY confirmation"
        }

    elif trend == "BEARISH" and near_resistance:
        return {
            "trend": trend,
            "zone": "RESISTANCE",
            "message": "Wait for SELL confirmation"
        }

    else:
        return {
            "trend": trend,
            "zone": "NONE",
            "message": "WAIT - Not at key level"
        }
        near_support = abs(price - support) / price < 0.002
