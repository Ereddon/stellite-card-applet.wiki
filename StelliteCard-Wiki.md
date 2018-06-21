# Security Design

## DRAFT 1

![](https://s8.postimg.cc/tl3yzto4l/Stellite_Card_draft_01-1.png)

The first security implementation. 
This design suffer from multiple request attack. The merchant could done multiple request to card without payer consent, and execute those request later on without card. 


## DRAFT 2

![](https://s8.postimg.cc/frfmasiol/Stellite_Card_txs_model_draft_02_rev2.png)

Added signature checking to make transaction only occur when card is in place (always at payer consent).

