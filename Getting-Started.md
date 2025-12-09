Once you have installed MCP-Dandan, it is time to verify that MCP communication is being properly collected and monitored.  
This guide is designed to help you get up and running with MCP-Dandan as quickly and easily as possible.

---

## 1. Launch Order

The correct launch sequence is critical for the proper operation of MCP-Dandan.  
Please strictly follow the order below.

### ① Launch MCP-Dandan (Backend + UI Auto-start)
Run the installed MCP-Dandan application.  
Internally, the MCP Proxy and Observer servers will start automatically.

### ② Launch Claude Desktop or Cursor
Open Claude Desktop or the Cursor editor.  
When the application calls a local MCP server, MCP-Dandan will automatically detect it.

### ③ Check Monitoring Status in the MCP-Dandan UI
Connected MCP servers will appear in the **MCP Servers** tab of the UI.  
The system is functioning normally **if tracked events appear in real-time**.

---

### ⚠️ Warning
If you launch the applications in the wrong order (e.g., Claude/Cursor first), the connection may not be recognized.  
**You must launch MCP-Dandan first, followed by Claude/Cursor.**

---

## 2. Quick Verification

Follow the steps below to immediately confirm that MCP-Dandan is working correctly.

✔ **It is a success if you see MCP Communication (Events) in the UI.**

For example:  
The **Details** section of the MCP-Dandan UI will display initialization process:

- MCP Communication logs  
- Tool Information  
- Execution Requests  
- Engine Analysis Results  
- (If an attack is detected, a popup will appear, and it will be recorded on the Dashboard)

<img width="800" height="440" alt="스크린샷 2025-12-09 155241" src="https://github.com/user-attachments/assets/a1586fc8-b4a6-4773-bc1c-79f22ae7b18f" />

---

### ❗ If nothing is displayed?

- Double-check the **Launch Order (Step 1)**  
- Verify that **Local MCP Server is enabled** in the Claude Desktop settings  
- Close and restart **MCP-Dandan**  
- Check if your **OS Firewall** is blocking local communication  

