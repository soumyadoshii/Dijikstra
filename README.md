# Google Maps and Graph Theory Visualizer  

This project is an **interactive web-based visualization tool** that demonstrates how Google Maps can use **Graph Theory** concepts (nodes, edges, and shortest path algorithms) to calculate routes. It simulates building a map with nodes and weighted edges, then finding the shortest path using **Dijkstra's Algorithm**.  

---

## 🚀 Features  

- **Add Nodes** – Dynamically create nodes (A, B, C, …) representing locations.  
- **Add Edges** – Connect nodes with weighted edges representing travel time (1–99 minutes).  
- **Update Edge Time** – Modify travel times between two nodes via an interactive modal.  
- **Shortest Path Finder** – Uses **Dijkstra’s Algorithm** to compute and highlight the optimal route between two nodes.  
- **Simulation Log** – Displays step-by-step updates of actions and pathfinding results.  
- **Interactive Graph** –  
  - Nodes are draggable  
  - Edges display travel times  
  - Hover and highlight effects for better visualization  
- **Responsive UI** – Built with **Tailwind CSS** for clean, modern styling.  
- **Reset Functionality** – Start fresh by clearing all nodes and edges.  

---

## 🛠️ Tech Stack  

- **HTML5** – Structure  
- **Tailwind CSS** – Styling  
- **Google Fonts (Inter)** – Typography  
- **D3.js (v7)** – Graph rendering and simulation  
- **JavaScript (ES6)** – Core logic, algorithms, and interactivity  

---


All logic, styling, and D3.js visualizations are contained in this single file.  

---

## 📖 How to Use  

1. Clone or download the project.  
2. Open the `index.html` file in a modern browser (Chrome, Edge, Firefox).  
3. Use the **Controls** panel:  
   - Click **Add Node** to add locations.  
   - Click **Add Edge** to connect nodes with travel times.  
   - Enter **Start Node** and **End Node** in the Path Finder, then click **Show Shortest Path**.  
   - Use **Update Time** to adjust edge weights.  
   - Click **Reset** to clear the graph.  

---

## 📚 Algorithm  

This project implements **Dijkstra’s Algorithm** for shortest path calculation:  
- Initialize all nodes with distance = ∞ (except start = 0).  
- Repeatedly pick the node with the smallest tentative distance.  
- Update distances of its neighbors.  
- Continue until the destination node is reached.  

---

## ✅ Requirements  

- Any modern web browser.  
- Internet connection (for Tailwind CSS and D3.js CDNs).  

---

## 💡 Future Improvements  

- Integrate real-world map data (Google Maps API).  
- Toggle between **directed/undirected** edges.  
- Step-by-step visualization of Dijkstra’s algorithm.  
- Save/Load graph functionality.  

---

## 📜 License  

This project is licensed under the **MIT License**. Feel free to use, modify, and share.  


