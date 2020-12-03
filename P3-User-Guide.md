# Introduction

The P3 receives a JMS message from P2 and sends a message to the broker. The microservice calculates the price to be chargedbased on the entry and exit of the vehicles. It must be ensured that the prices can change depending on the day. Exceptions are also found, an example would be that a car is detected when entering but not recognized when exiting because it is towed on a trailer.

# Contracts

P2-Image Recognition