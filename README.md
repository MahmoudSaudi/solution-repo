https://roadmap.sh/projects/server-stats
#!/bin/bash

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
NC='\033[0m' # بدون لون

line() { echo "----------------------------------------"; }

echo -e "${CYAN}========================================${NC}"
echo -e "${CYAN}     SERVER PERFORMANCE STATS${NC}"
echo -e "${CYAN}     $(date)${NC}"
echo -e "${CYAN}========================================${NC}"

echo -e "\n${YELLOW}[1] Total CPU Usage${NC}"
read -r _ u1 n1 s1 i1 w1 irq1 sirq1 st1 _ < /proc/stat
idle1=$((i1 + w1))
total1=$((u1 + n1 + s1 + i1 + w1 + irq1 + sirq1 + st1))

sleep 1

read -r _ u2 n2 s2 i2 w2 irq2 sirq2 st2 _ < /proc/stat
idle2=$((i2 + w2))
total2=$((u2 + n2 + s2 + i2 + w2 + irq2 + sirq2 + st2))

total_diff=$((total2 - total1))
idle_diff=$((idle2 - idle1))

if [ "$total_diff" -gt 0 ]; then
  cpu_usage=$(awk -v t="$total_diff" -v i="$idle_diff" 'BEGIN{printf "%.2f", (t-i)*100/t}')
else
  cpu_usage="0.00"
fi
echo "Total CPU Usage: ${cpu_usage}%"

# بنستخدم free -b ونحسب من الأرقام، ونعرض available (الأهم)
echo -e "\n${YELLOW}[2] Memory Usage${NC}"
mem_total=$(free -b | awk '/^Mem:/{print $2}')
mem_used=$(free -b  | awk '/^Mem:/{print $3}')
mem_free=$(free -b  | awk '/^Mem:/{print $4}')
mem_avail=$(free -b | awk '/^Mem:/{print $7}')

mem_pct=$(awk -v u="$mem_used" -v t="$mem_total" 'BEGIN{printf "%.2f", u*100/t}')

echo "Total:     $(numfmt --to=iec "$mem_total")"
echo "Used:      $(numfmt --to=iec "$mem_used")"
echo "Free:      $(numfmt --to=iec "$mem_free")"
echo "Available: $(numfmt --to=iec "$mem_avail")  <-- اللي برنامج جديد يقدر ياخده"
echo "Usage:     ${mem_pct}%"

echo -e "\n${YELLOW}[3] Disk Usage (/)${NC}"
disk_total=$(df -B1 / | awk 'NR==2{print $2}')
disk_used=$(df -B1  / | awk 'NR==2{print $3}')
disk_free=$(df -B1  / | awk 'NR==2{print $4}')
disk_pct=$(df -h /    | awk 'NR==2{print $5}')

echo "Total: $(numfmt --to=iec "$disk_total")"
echo "Used:  $(numfmt --to=iec "$disk_used")"
echo "Free:  $(numfmt --to=iec "$disk_free")"
echo "Usage: ${disk_pct}"

echo -e "\n${YELLOW}[4] Top 5 Processes by CPU Usage${NC}"
ps -eo pid,user,%cpu,%mem,comm --sort=-%cpu | head -n 6

echo -e "\n${YELLOW}[5] Top 5 Processes by Memory Usage${NC}"
ps -eo pid,user,%cpu,%mem,comm --sort=-%mem | head -n 6
