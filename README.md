# PacketGlobe 🌍📡
Visualize network traffic paths from Wireshark PCAP files on Google Earth.

## 📌 Overview
PacketGlobe processes packet capture (`.pcap`) files, identifies the geographic locations of source and destination IP addresses, and generates a KML file you can load into Google Earth to see the network paths drawn on the globe.

## 🚀 Features
- Reads and parses PCAP files with [`dpkt`](https://github.com/kbandla/dpkt).
- Uses [`GeoLiteCity`](https://dev.maxmind.com/geoip) database to find IP geolocations.
- Generates **KML** lines between source and destination IPs.
- View the network connections in **Google Earth**.

---

## 🛠 Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/remilsalim/PacketGlobe.git
   cd PacketGlobe

2. **Install dependencies**
  pip install dpkt pygeoip

3. **Download GeoLiteCity.dat**
  Create a free account at MaxMind.
  Download the GeoLite Legacy City database (GeoLiteCity.dat).
  Place GeoLiteCity.dat in the project folder next to main.py.

4. **Prepare your PCAP file**
   Capture network traffic using Wireshark or similar tools.
  Save the capture as a .pcap file.

5. **Update the script with your PCAP file name**
     In main.py, replace:
     f = open('Your Wireshark File', 'rb')
      with
   f = open('your_capture.pcap', 'rb')

6. **Run the script and generate KML**
     python main.py > output.kml

7. **View results in Google Earth**
   Open output.kml in Google Earth.
   See the network paths drawn between source and destination IPs.
  
