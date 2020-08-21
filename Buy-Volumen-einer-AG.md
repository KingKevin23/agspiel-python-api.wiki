```python
import agspiel

api = agspiel.api.Api("80ntu1ttmrd8fpmft2st49bud4")
ag = api.get_ag(100001)
buyvolumen = 0

for order in ag.orders:
    if order.typ == "buy":
        buyvolumen += order.limit * order.stueckzahl

print(buyvolumen)
```