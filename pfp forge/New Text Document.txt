const dropZone = document.getElementById('dropZone');
const imageUpload = document.getElementById('imageUpload');
const styleSelect = document.getElementById('styleSelect');
const generateBtn = document.getElementById('generateBtn');
const results = document.getElementById('results');
const loading = document.getElementById('loading');
let uploadedImage = null;

// Drag & drop
['dragover', 'dragenter'].forEach(evt => {
  dropZone.addEventListener(evt, e => { e.preventDefault(); dropZone.style.borderColor = '#ffd700'; });
});
['dragleave', 'dragend'].forEach(evt => {
  dropZone.addEventListener(evt, () => { dropZone.style.borderColor = 'rgba(255,255,255,0.4)'; });
});
dropZone.addEventListener('drop', e => {
  e.preventDefault();
  dropZone.style.borderColor = 'rgba(255,255,255,0.4)';
  const file = e.dataTransfer.files[0];
  if (file && file.type.startsWith('image/')) handleImage(file);
});
dropZone.addEventListener('click', () => imageUpload.click());
imageUpload.addEventListener('change', e => {
  if (e.target.files[0]) handleImage(e.target.files[0]);
});

function handleImage(file) {
  const reader = new FileReader();
  reader.onload = e => {
    uploadedImage = e.target.result;
    dropZone.innerHTML = `<img src="${uploadedImage}" style="max-width:100%;max-height:200px;border-radius:12px;">`;
    styleSelect.classList.remove('hidden');
  };
  reader.readAsDataURL(file);
}

// Generate PFPs
generateBtn.addEventListener('click', async () => {
  if (!uploadedImage) return alert("Upload an image first!");
  
  loading.classList.remove('hidden');
  results.classList.add('hidden');
  results.innerHTML = '';

  const style = document.getElementById('style').value;
  const prompts = {
    anime: "anime portrait, highly detailed, studio ghibli style, vibrant colors",
    egirl: "egirl aesthetic, pink hair, heart eyes, tumblr filter, kawaii",
    vsco: "vsco girl, golden hour, film grain, soft pastel tones",
    cyberpunk: "cyberpunk neon, glowing eyes, rain, blade runner style",
    sketch: "detailed pencil sketch, crosshatching, black and white art"
  };

  // Generate 5 variations
  for (let i = 0; i < 5; i++) {
    try {
      const response = await fetch('https://api.replicate.com/v1/predictions', {
        method: 'POST',
        headers: {
          'Authorization': 'Token r8_YOUR_REPLICATE_KEY_HERE', // ← GET FREE AT replicate.com
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          version: "1e8ee52f1d2f1aa3519e68c4a3a4a97e7c41c09ca44d3c81d4d6c4f1a56e5c8a", // fofr/sdxl-emoji (fast & free)
          input: {
            image: uploadedImage,
            prompt: prompts[style] + `, variation ${i+1}, high quality`,
            negative_prompt: "blurry, low quality, watermark"
          }
        })
      });

      let prediction = await response.json();
      // Poll until done
      while (prediction.status !== 'succeeded' && prediction.status !== 'failed') {
        await new Promise(r => setTimeout(r, 1000));
        const poll = await fetch(prediction.urls.get, { headers: { Authorization: 'Token r8_...' }});
        prediction = await poll.json();
      }

      if (prediction.status === 'succeeded') {
        const img = document.createElement('img');
        img.src = prediction.output;
        img.classList.add('result-img');
        img.onclick = () => downloadImage(prediction.output, `pfp-${style}-${i+1}.png`);
        
        const wm = document.createElement('div');
        wm.className = 'watermark';
        wm.textContent = 'PFP Forge';
        img.appendChild(wm);
        
        results.appendChild(img);
      }
    } catch (e) { console.error(e); }
  }

  loading.classList.add('hidden');
  results.classList.remove('hidden');
});

function downloadImage(url, filename) {
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  a.click();
}

// Pro link (Gumroad)
document.getElementById('proLink').addEventListener('click', e => {
  e.preventDefault();
  window.open('https://your-gumroad-link.gumroad.com/l/pfpforge-pro', '_blank');
});