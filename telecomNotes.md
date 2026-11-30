### OSS Operations Suport System
- It is network facing: It is a collection of software that handles the managing n/w hardware, performance, fix things the moment it breaks.
  Basically manage the  health and stability of network.
### BSS Business Support System
- It is customer facing: it is a collection of software: manages customerInfo, order information, billing and revenue.

### Fault Management System
- It is an active intelligence system which keeps the network reliable.
  When an incident is raised, it analyses the root causes, raises a fix. 
  It is automatic, most of the times.
  Service disruptions is kept to a minimum.

- How to test it?
  Verify the alarm. ensure that the systems correctly receive the alarm.
  Confirm if the system can diagnose the fault's severity and it's location.
  Validate the resolution. Test the recovery procedure and notifications.
  Verify the reporting: system must generate accurate reports for analysis.
  
### Billing system
 - Very critical as it is directly linked to company's revenue and customer's trust.
  A billing system has to record every bit of usage.
  apply rules to check if the customer is on a basic plan, do they have discounts,
  generate invoice.
  process the payment.

- how to test it?
  Ensure usage records are captured correctly.
  Validate the charges calculated for various plans.
  Confirm that the invoices are accurate, clear and contains required information.
  Verify that the payment is processed and customer accounts are updated successfully.

### Consider four keys in telecom testing:
- Integration testing : OSS and BSS must talk to each other seamlessly
- Performance testing : system should handle peak traffic
- Security testing : customer info must not be leaked 
- E2E customer journey : from the moment they sign up till the service is activated and bill payment is completed.

### 4 step framework in telecom:
- Define the system
- Why does it exist: what problem does it solves?
- Strategy to test it : mention logic testing points.
- Explain the impact: network reliability, happy customers and generating revenue.

### Computer networks
- PAN: personal Area Network:  Example:laptop connected to bluetooth headset, mobile connected to smartwatch
Imagine a telecom operator providing network services to a multinational company:
- LAN connects computers inside each branch. Example: Office laptops, printers and other devices.
- WLAN provides wireless access to employees. Example: Office wi-fi
- MAN connects multiple offices across a city. Example: banks connected to it's multiple branches in a city
- WAN connects branches across different cities.
- VPN provides secure communication.
- SD-WAN (using Versa) intelligently manages traffic over WAN connections.
- SAN connects data centre servers to storage.

### Network terminology
- IP address: internet protocol address: unique address assigned to a device on the network
- BGP and static rounting: static is manual configuration by admin it will tell th erouter how to transfer data to the destination by providing th enext hop
  BGP is dynamic, routers will talk to each other and understand which path to take.
- Subnet mask: is a 32-bit number used in IPv4 networks to identify which part of an IP address represents the network and which part represents the host (device).
  In simple words, a subnet mask helps a computer understand:
  Which network it belongs to.
  Which devices are in the same network.
  When it needs to send data through a router to reach another network.
- MPLS: multi protocol label switching, forwards data using labels.
  For example: Bengaluru office sends data to Mumbai. The MPLS provider forwards the data using labels. Mumbai office receives the data.
- 4G and 5G are generations of mobile network technology used for wireless communication, internet access, voice calls, video streaming, and data transfer.
  4G = Fourth Generation
  5G = Fifth Generation
  5G is the newer generation and offers higher speeds, lower latency, and support for more connected devices.
- switch connects different devices on a LAN
- router connects different networks

### what happens when you make a call via your mobile?
SIM stands for Subscriber Identity Module.
It is a small chip in your mobile phone that stores information used to identify and authenticate 
your mobile subscription on a network such as Airtel, Jio, or Vi.
Your SIM is your identity card on the mobile network. Your phone and Airtel's towers and servers do the actual communication work.

Airtel's network processes your call request.
Your phone communicates with a nearby Airtel mobile tower.
The tower forwards the request to Airtel's core network.
Airtel checks the destination number and identifies the network serving that number.
The call is routed to the recipient's network.
If your friend also uses Airtel, the call may remain within Airtel's network.
If your friend uses Jio or Vi, Airtel connects the call to that operator's network.

Your friend's phone starts ringing
The recipient's network locates their phone and sends a signal to it.
Their phone starts ringing.
When they answer, the call connection is established.

When you speak:
Your phone's microphone captures your voice.
Your phone converts your voice into digital audio data.
The data travels wirelessly to the Airtel tower.
Airtel's network transports it toward the recipient.
The recipient's phone converts the digital data back into sound.

### What does CRM do?
For example, imagine you use Airtel and call customer care because your internet is not working.
The customer care executive may use CRM software to:
Find your customer account using your mobile number.
View your customer details.
Check your current plan and recharge history.
View your previous complaints.
Register a new complaint.
Track whether your issue has been resolved.

### what is order management sytem?
Order placed: Customer requests a new SIM.
Order received: Company receives the request.
Order processing: Company verifies customer details.
Order approved: The order is confirmed.
Order dispatched: SIM is sent for delivery.
Order delivered: Customer receives the SIM.
This entire process is called Order Management.

### inventory management system?
Suppose the warehouse has:
1,000 Airtel SIM cards.
500 routers.
200 broadband modems.

Inventory management helps the company:
Track available stock.
Check how many products are sold.
Identify low-stock products.
Reorder products when necessary.
Avoid excess stock and shortages.

### How OMS and IMS work together?
Customer places an order for a SIM -> Order Management receives the order -> Inventory management checks if stocks are available -> Order is confirmed and 
dispatched -> customer receives the SIM card


  
