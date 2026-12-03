*This project has been created as part of the 42 curriculum by ikrozas.*

# NetPractice

## Description

**NetPractice** is a practical networking project in the 42 curriculum designed to introduce the fundamentals of computer networking and TCP/IP addressing. Through 10 progressive interactive levels in a simulated web environment, the objective is to diagnose and fix non-functioning network topologies so that hosts, routers, and external networks can communicate properly.

By solving these exercises, this project covers essential networking principles such as configuring valid IPv4 host addresses, calculating subnet masks (CIDR and decimal notation) to avoid address overlapping, setting up default gateways, and defining static routing tables across multiple routers and switches.

---

## Instructions

### 1. Running the Training Interface

1. Download the archive attached to the NetPractice project page on the 42 intranet and extract its contents into a local directory.
2. Open a terminal inside the extracted folder and run the provided launch script:
   ```bash
   ./run.sh
   ```
   This script starts a local web server and automatically opens the NetPractice interface in your default web browser.
3. **Alternative manual launch:** If `run.sh` does not work due to browser security restrictions or environment settings, start a local Python HTTP server manually:
   ```bash
   python3 -m http.server 49242
   ```
   Then open your browser and navigate to `http://localhost:49242`.

### 2. Completing Levels and Exporting Configurations

1. On the welcome screen, select the **Training** tab, enter your exact **42 intranet login**, and click **Start!** (this ensures the generated exercises match your user profile for Moulinette evaluation).
2. For each of the 10 levels, modify the unshaded IP address, subnet mask, and routing table fields to satisfy all connection goals listed at the top of the page.
3. Click **Check again** to verify the configuration. Once all goals display `OK - Congratulations!!`, click **Get my config** to download the configuration file before advancing via **Next level**.

### 3. Submission Requirements

* All **10 exported configuration files** (one per level, from level 1 to level 10, generated under your personal login in the Training tab) must be placed directly at the **root of your Git repository**, alongside this `README.md` file.

---

## Resources

### Networking Concepts Studied

* **OSI Model & TCP/IP Stack:** Understanding how data encapsulation, Layer 2 (Data Link / MAC addressing via switches), and Layer 3 (Network / IP routing via routers) interact to deliver packets across networks.
* **IPv4 Addressing & Subnetting:** Differentiating network addresses, usable host ranges, broadcast addresses, and public vs. private IP ranges (RFC 1918), as well as calculating subnetworks using decimal subnet masks and CIDR notation (`/0` to `/32`).
* **Default Gateways & Static Routing:** Configuring next-hop gateways (`0.0.0.0/0` or `default`) on end hosts and defining specific CIDR routes on routers to forward packets and ensure valid return paths between distinct subnetworks.
* **Routers vs. Switches:** Distinguishing between switches (which forward frames within the same local broadcast domain) and routers (which connect separate IP subnetworks and route traffic between them).

### Classic References

* [RFC 791 — Internet Protocol (IPv4 Specification)](https://datatracker.ietf.org/doc/html/rfc791)
* [RFC 1918 — Address Allocation for Private Internets](https://datatracker.ietf.org/doc/html/rfc1918)
* [RFC 4632 — Classless Inter-domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc4632)
* [Cloudflare Learning Center — What is a Subnet? / What is Routing?](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
* [Beej's Guide to Network Concepts](https://beej.us/guide/bgnet0/)

### Use of AI

In accordance with the 42 AI guidelines, an AI assistant (Gemini) was used as a learning and verification tool during the completion of this project:

* **Tasks and Project Parts:** AI was used to double-check CIDR subnetting calculations (such as `/25`, `/26`, `/27`, `/28`, and `/30` block boundaries), troubleshoot specific routing errors in levels 7 through 10 (such as missing reverse routes and private IP filtering on the simulated Internet node), and structure this `README.md` file according to the subject specifications.
* **Validation:** Every suggested IP range, subnet mask, and static route was manually verified using subnet calculations and tested directly inside the NetPractice simulator to ensure full comprehension ahead of peer-evaluation.