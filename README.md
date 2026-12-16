def hcn(candles):

    v = max(candles)
    c = candles.count(v)

    return c

candles = [3, 2, 1, 3]

print(hcn(candles))
