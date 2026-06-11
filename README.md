version: '3.8'

services:
  base-node:
    image: ghcr.io/base-org/node:latest
    volumes:
      - base_data:/db
    ports:
      - "8545:8545" # RPC
      - "8546:8546" # WS
    environment:
      - NODE_TYPE=full
      - OP_NODE_NETWORK_P2P_BOOTNODES=enr:-J24QN_6_hC6O23B58J8...
      - OP_NODE_L1_ETH_RPC=https://alchemy.com

volumes:
  base_data:
