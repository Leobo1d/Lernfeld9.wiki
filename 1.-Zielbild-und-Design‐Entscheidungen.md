Ziel:
- Das Netzwerk soll reproduzierbar, störungsarm und nachvollziehbar aufgebaut werden.
- Die Konfiguration soll mit der IPAM konsistent bleiben.
- Jede Entscheidung soll technisch begründet sein (Wartbarkeit, Skalierbarkeit, Fehlersicherheit).

Design-Entscheidungen:
- VLAN-Standortnetze als GUA aus 2001:db8::/32.
- Transportnetze (Transit) als ULA aus fd00:db8::/32.
- Router-zu-Switch als Routed Port (kein Trunk).
- Dynamisches Routing mit OSPFv3.

Warum sinnvoll:
- Klare Trennung zwischen Nutznetzen (GUA) und Infrastruktur (ULA).
- Gute Lesbarkeit der Adressen durch Standort- und VLAN-Hextext.
- Skalierbar und wartbar bei späteren Erweiterungen.