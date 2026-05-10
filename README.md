import os
import time

def speak():
    os.system('espeak "Welcome SHADOW HUNTER Tools"')

def loading():
    print("\nLoading", end="")
    for i in range(5):
        print(".", end="", flush=True)
        time.sleep(0.4)
    print("\n")

def banner():
    os.system("clear")
    print("\033[1;32m")
print("███████╗██╗  ██╗ █████╗ ██████╗  ██████╗ ██╗    ██╗    ██╗  ██╗██╗   ██╗███╗   ██╗████████╗███████╗██████╗ ")
print("██╔════╝██║  ██║██╔══██╗██╔══██╗██╔═══██╗██║    ██║    ██║  ██║██║   ██║████╗  ██║╚══██╔══╝██╔════╝██╔══██╗")
print("███████╗███████║███████║██║  ██║██║   ██║██║ █╗ ██║    ███████║██║   ██║██╔██╗ ██║   ██║   █████╗  ██████╔╝")
print("╚════██║██╔══██║██╔══██║██║  ██║██║   ██║██║███╗██║    ██╔══██║██║   ██║██║╚██╗██║   ██║   ██╔══╝  ██╔══██╗")
print("███████║██║  ██║██║  ██║██████╔╝╚██████╔╝╚███╔███╔╝    ██║  ██║╚██████╔╝██║ ╚████║   ██║   ███████╗██║  ██║")
print("╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝╚═════╝  ╚═════╝  ╚══╝╚══╝     ╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═══╝   ╚═╝   ╚══════╝╚═╝  ╚═╝")
print("\nCHANDPUR CYBER TEAM TOOLKIT v5\n")
    print("Owner: SHADOW HUNTER | CHANDPUR CYBER TEAM | Senior Admin\n")

def save_report(name, data):
    with open(name, "w") as f:
        f.write(data)
    print(f"\nReport saved as {name}")

def nmap_scan():
    target = input("Target: ")
    loading()
    result = os.popen(f"nmap {target}").read()
    print(result)
    save_report("nmap_report.txt", result)

def whois_lookup():
    domain = input("Domain: ")
    loading()
    result = os.popen(f"whois {domain}").read()
    print(result)
    save_report("whois_report.txt", result)

def ip_info():
    ip = input("IP: ")
    loading..()
    result = os.popen(f"curl ipinfo.io/{ip}").read()
    print(result)
    save_report("ip_report.txt", result)

def headers():
    url = input("URL: ")
    loading()
    result = os.popen(f"curl -I {url}").read()
    print(result)
    save_report("header_report.txt", result)

def password_checker():
    pwd = input("Password: ")
    score = 0
    if len(pwd) >= 8: score+=1
    if any(c.isdigit() for c in pwd): score+=1
    if any(c.isupper() for c in pwd): score+=1
    if any(c in "!@#$%^&*" for c in pwd): score+=1
    print(f"Strength: {score}/4")

def menu():
    print("\n[1] Network Scan (Nmap)")
    print("[2] Whois Lookup")
    print("[3] IP Info")
    print("[4] Website Headers")
    print("[5] Password Checker")
    print("[0] Exit")

# ===== MAIN =====

speak()

while True:
    banner()
    menu()
    ch = input("\nSelect: )

    if ch == "1":
        nmap_scan()
    elif ch == "2":
        whois_lookup()
    elif ch == "3":
        ip_info()
    elif ch == "4":
        headers()
    elif ch == "5":
        password_checker()
    elif ch == "0":
        break
    else:
        print("Invalid!")

    input("\nPress Enter..."# Shadow-Hunter-
