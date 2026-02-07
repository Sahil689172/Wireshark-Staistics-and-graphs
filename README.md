# Wireshark Statistics and Graph Analysis

A Python-based network traffic analysis tool that processes Wireshark packet capture files and generates statistical insights and visualizations.

## Overview

This project analyzes network traffic captured in Wireshark format (`.pcapng`) and processes exported statistics from Wireshark to provide:
- Traffic pattern visualizations over time
- Protocol hierarchy analysis
- Network conversation statistics
- Performance metrics calculation

## Files Description

- **`exp7.pcapng`** - Wireshark packet capture file containing network traffic data
- **`Stasitics.ipynb`** - Jupyter notebook with the main analysis code
- **`protocol.csv`** - Protocol statistics exported from Wireshark
- **`conversation.csv`** - Network conversation data exported from Wireshark
- **`Staistics and Graphs.pdf`** - Documentation/report of the analysis

## Features

### 1. Traffic Visualization
- **Total Traffic (Frame)** - Overall packet count over time
- **TCP Traffic** - Transmission Control Protocol packets
- **UDP Traffic** - User Datagram Protocol packets
- **HTTP/HTTPS Traffic** - Web traffic on ports 80 and 443
- **DNS Traffic** - Domain Name System queries

### 2. Protocol Analysis
- Total packet count
- Data size vs header size calculation
- Protocol distribution analysis
- Bits per second calculations

### 3. Conversation Analysis
- Maximum data communication pairs
- Average inter-packet time between address pairs
- Packet count between network address pairs
- Bidirectional traffic analysis

## Requirements

Install the required Python packages:

```bash
pip install scapy matplotlib numpy pandas
```

## Usage

1. **Open the Jupyter Notebook:**
   ```bash
   jupyter notebook Stasitics.ipynb
   ```

2. **Upload your packet capture file:**
   - The notebook will prompt you to upload `exp7.pcapng` (or modify the filename in the code)

3. **Upload CSV files:**
   - Upload `protocol.csv` and `conversation.csv` exported from Wireshark

4. **Run the cells:**
   - Execute cells sequentially to generate graphs and statistics

## Key Metrics Calculated

- **Total Packets**: Count of all captured packets
- **Data Size**: Payload data size (HTTP, TLS, SSL, FTP, SMTP, etc.)
- **Header Size**: Total bytes minus data size
- **Maximum Bytes Transferred**: Largest data transfer between two addresses
- **Average Inter-Packet Time**: Time between consecutive packets in a conversation

## Output

The notebook generates:
- Line graphs showing packets per second over time for different protocol types
- Statistical summaries printed to the console
- DataFrames with cleaned and processed network data

## Notes

- The analysis handles both IPv4 and IPv6 addresses
- CSV files are automatically cleaned to remove formatting issues (quotes, whitespace)
- Graphs use 1-second intervals for time-based analysis
- The project was developed in Google Colab but can run in any Jupyter environment

## Technologies Used

- **Scapy** - Packet manipulation and analysis
- **Matplotlib** - Data visualization
- **NumPy** - Numerical computations
- **Pandas** - Data manipulation and analysis

## License

This project is for educational and network analysis purposes.
