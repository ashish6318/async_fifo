# Asynchronous FIFO

A Verilog implementation of an asynchronous dual-clock FIFO for safe data transfer between different clock domains.

## Problem Statement

When two digital systems operate at different clock frequencies, direct data transfer causes **metastability** — unpredictable circuit behavior due to timing violations.

## Solution

This async FIFO acts as a buffer between clock domains using:
- **Gray code pointers** — only 1 bit changes per increment, ensuring safe sampling
- **Two-stage synchronizers** — reduces metastability probability to near-zero
- **Full/Empty flags** — prevents overflow and underflow conditions

## Architecture

```
Write Clock Domain          Read Clock Domain
      │                            │
      ▼                            ▼
┌──────────┐    ┌────────┐    ┌──────────┐
│  Write   │───►│ Memory │───►│   Read   │
│  Pointer │    │  (RAM) │    │  Pointer │
└────┬─────┘    └────────┘    └────┬─────┘
     │                              │
     └───── Synchronizers ◄────────┘
```

## Files

| File | Description |
|------|-------------|
| `rtl/async_fifo.v` | Main FIFO module |
| `rtl/fifomem.v` | Dual-port RAM storage |
| `rtl/wptr_full.v` | Write pointer + full flag logic |
| `rtl/rptr_empty.v` | Read pointer + empty flag logic |
| `rtl/sync_r2w.v` | Read-to-write synchronizer |
| `rtl/sync_w2r.v` | Write-to-read synchronizer |

## Parameters

| Parameter | Description |
|-----------|-------------|
| `DSIZE` | Data width (bits) |
| `ASIZE` | Address width (FIFO depth = 2^ASIZE) |
| `FALLTHROUGH` | Low-latency mode |

## Usage

```verilog
async_fifo #(
    .DSIZE(8),
    .ASIZE(4)
) fifo_inst (
    .wclk(clk_100mhz), .wrst_n(rst_n), .winc(wr_en), .wdata(data_in), .wfull(full),
    .rclk(clk_50mhz),  .rrst_n(rst_n), .rinc(rd_en), .rdata(data_out), .rempty(empty)
);
```

## Simulation

```bash
cd sim
make
```

## Applications

- Clock domain crossing in SoCs
- UART/SPI/I2C buffers
- Network packet buffering
- Audio/Video streaming interfaces

## License

MIT License
