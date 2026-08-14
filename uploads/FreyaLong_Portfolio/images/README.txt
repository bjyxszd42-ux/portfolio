Put your images in this folder, then reference them in index.html.

Suggested filenames (match what index.html expects):
  headshot.jpg    - your professional headshot
  simulator.png   - container-loading simulator screenshot or diagram
  rag.png         - RAG knowledge base architecture or query screenshot

In index.html, find the "REPLACE" comments and swap the dashed
placeholder for an <img> tag, for example:

  <div class="imgbox"><img src="images/simulator.png" alt="Container-loading simulator"></div>

For the headshot at the top:

  <div class="headshot"><img src="images/headshot.jpg" alt="Fei (Freya) Long"></div>
