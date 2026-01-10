!DOCTYPE html>
<form name="contact" netlify>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Yumzi.com</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
body{font-family:'Roboto',sans-serif;background:#fffaf0;color:#4b3b2a;margin:0;line-height:1.6;}
a{text-decoration:none;color:inherit;}
header{background:#8b5e3c;color:#fff;position:sticky;top:0;z-index:1000;}
nav{display:flex;justify-content:space-between;align-items:center;width:90%;margin:auto;padding:15px 0;}
nav ul{display:flex;gap:20px;}
nav ul li a:hover{text-decoration:underline;}
.hero{
  padding:80px 20px;
  text-align:center;
  background: url("C:/Users/LENOVO/Desktop/yumzi/last.png") no-repeat center center/cover; /* <-- Replace with your own image URL */
  color:#fff;
  position:relative;
}
.hero::after{content:"";position:absolute;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.35);}
.hero h2,.hero p{position:relative;z-index:1;}
.hero h2{font-size:3rem;margin-bottom:20px;}
.hero p{font-size:1.2rem;max-width:600px;margin:auto;}
section{padding:60px 20px;width:90%;margin:auto;}
section h2{font-size:2rem;margin-bottom:30px;text-align:center;color:#dacc86;}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:30px;}
.card{background:#fff8f0;border-radius:12px;overflow:hidden;box-shadow:0 4px 15px rgba(0,0,0,0.1);padding:15px;transition:transform 0.3s;}
.card img{width:100%;height:180px;object-fit:cover;border-radius:12px 12px 0 0;}
.card:hover{transform:scale(1.03);cursor:pointer;}
.card h3{color:#8b5e3c;margin-bottom:10px;}
.card p{font-size:0.95rem;}
.contact-form{max-width:600px;margin:auto;background:#fff8f0;padding:30px;border-radius:12px;box-shadow:0 4px 10px rgba(0,0,0,0.1);}
.contact-form input,.contact-form textarea{width:100%;padding:12px;margin-bottom:15px;border-radius:8px;border:1px solid #ccc;font-size:1rem;}
.contact-form button{background:#8b5e3c;color:#fff;padding:12px 25px;border:none;border-radius:8px;cursor:pointer;font-size:1rem;}
.contact-form button:hover{background:#6e4730;}
footer{background:#4b3b2a;color:#fff;text-align:center;padding:30px 20px;}
footer a{color:#f5e4d7;}

/* ===== Modal Styles ===== */
#modal-bg{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.6);justify-content:center;align-items:center;z-index:10000;}
#modal{background:#fff8f0;padding:30px;border-radius:12px;max-width:600px;width:90%;max-height:90vh;overflow-y:auto;position:relative;}
#modal h3{color:#8b5e3c;margin-bottom:10px;}
#modal ul{margin-left:20px;margin-bottom:15px;}
#modal button{position:absolute;top:15px;right:15px;background:#8b5e3c;color:#fff;border:none;padding:8px 12px;border-radius:8px;cursor:pointer;}
#modal button:hover{background:#6e4730;}

@media(max-width:768px){.hzero h2{font-size:2.2rem;}nav ul{flex-direction:column;gap:10px;margin-top:10px;}}
</style>
</head>
<body>

<header>
<nav>
<h1 id="site-name">Yumzi</h1>
<ul>
<li><a href="#story">My Story</a></li>
<li><a href="#recipes">Recipes</a></li>
<li><a href="#tips">Tips</a></li>
<li><a href="#diets">Diets</a></li>
<li><a href="#blog">Blog</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>
</header>

<section class="hero">
<h2 id="hero-title">Crave & Create</h2>
<p id="hero-subtitle">Dive into delicious, nutrient-packed meals and uncover the secrets to effortless gourmet cooking.</p>
</section>

<section id="story">
<h2>Our Story & Mission</h2>
<p>"Cooking has always been at the heart of our family. From early mornings in the kitchen to festive dinners that bring everyone together, my family has nurtured flavors, techniques, and secrets passed down through generations. I’m Yasmeen Badran, and I’ve grown up tasting, learning, and perfecting every dish alongside my family. This website is my way of sharing our culinary treasures with the world — so you can bring a little piece of our kitchen into yours."</p>
</section>

<section id="recipes">
<h2>Featured Recipes</h2>
<div class="cards" id="recipes-container"></div>
</section>

<section id="tips">
<h2>Cooking Tips</h2>
<div class="cards" id="tips-container"></div>
</section>

<section id="diets">
<h2>Niche Diets</h2>
<div class="cards" id="diets-container"></div>
</section>

<section id="blog">
<h2>Latest Blog Posts</h2>
<div class="cards" id="blog-container"></div>
</section>

<section id="contact">
<h2>Contact Us</h2>
<form class="contact-form" action="mailto:yasmeen.badran17@gmail.com" method="post" enctype="text/plain">
  <input type="text" name="name" placeholder="Your Name" required>
  <input type="email" name="email" placeholder="Your Email" required>
  <textarea name="message" rows="5" placeholder="Your Message" required></textarea>
  <button type="submit">Send Message</button>
</form>

</section>

<footer>
<p>&copy; 2026 <span id="footer-name">Yumzi</span>. All rights reserved. Follow us on <a href="https://www.instagram.com/_beadify_beads_/">Instagram</a>.</p>
</footer>

<!-- ===== Modal ===== -->
<div id="modal-bg">
<div id="modal">
<button onclick="closeModal()">Close</button>
<h3 id="modal-title"></h3>
<h4>Ingredients:</h4>
<ul id="modal-ingredients"></ul>
<h4>Method:</h4>
<ol id="modal-method"></ol>
</div>
</div>

<script>
// ===== EDITABLE DATA =====
const siteData = {
    siteName: "Yumzi",
    heroTitle: "Crave & Create",
    heroSubtitle: "Dive into delicious, nutrient-packed meals and uncover the secrets to effortless gourmet cooking.",
    recipes:[
        {title:"Maqloubeh",desc:"Palestinian comfort food, deliciously flipped for a stunning presentation.",
         img:"C:/Users/LENOVO/Desktop/yumzi/palestinennemaklouba.jpg",
         serves:"4 - 5", time:"1hr & 15min", tip:"Soak rice and serve hot for perfect fluffiness.",
         ingredients:["2 potatoes, peeled and sliced","1 eggplant, sliced","1 small cauliflower, cut into florets","6 chicken pieces","4 cups basmati rice","½ tsp spices (cinnamon, black pepper, turmeric, cardamom)","½ cup olive oil","Salt to taste","Water for cooking"],
         method:["Fry the sliced potatoes, eggplant, and cauliflower in olive oil until golden. Remove and drain.","In a large pot, arrange the chicken pieces at the bottom. Layer the fried vegetables on top.","Mix the rice with the spices and a little salt, then spread it evenly over the vegetables.","Add water until it just covers the rice. Cook on medium heat until the chicken is fully cooked and the rice is tender.","Allow to cool slightly, then carefully invert the pot onto a serving platter. Serve warm."]
        },
        {title:"Tabouleh",desc:"Fresh, vegan Levantine salad with parsley, tomatoes, and bulgur.",
         img:"C:/Users/LENOVO/Desktop/yumzi/tabatab.jpg",
         serves:"4 - 6", time:"20 min", tip:"Chop the parsley very finely for a smoother texture and mix well with lemon juice to bring out freshness.",
         ingredients:["½ cup bulgur","3 cups fresh parsley, finely chopped","½ cup fresh mint leaves, finely chopped","3 medium tomatoes, diced","1 medium onion, finely chopped","¼ cup olive oil","¼ cup fresh lemon juice","1 tbsp salt (adjust to taste)"],
         method:["Soak the bulgur in cold water for 15–20 minutes, then drain well.","In a large bowl, combine bulgur, parsley, mint, tomatoes, and onion.","Drizzle with olive oil and lemon juice, then season with salt. Mix thoroughly.","Chill for 30 minutes before serving for best flavor."]
        },
        {title:"Musakhan",desc:"Palestinian flavor, sumac-kissed and irresistible.",
         img:"C:/Users/LENOVO/Desktop/yumzi/d8bbf043d119220f5d64cb1684177c4d.jpg",
         serves:"4 - 6", time:"1 hour", tip:"Cook onions slowly on low heat for maximum sweetness and caramelization.",
         ingredients:["4 chicken pieces","4 large onions, thinly sliced","1 cup olive oil (or more for cooking onions)","½ cup sumac","1 tsp allspice (optional)","Salt and black pepper, to taste","4 large pieces of taboon bread","Pine nuts, toasted"],
         method:["Heat olive oil in a large pan and sauté onions until golden brown and caramelized.","Add chicken pieces, season with salt, pepper, sumac, and allspice. Cook until the chicken is fully done.","Place taboon bread on a serving platter. Spread the chicken and onion mixture over the bread.","Garnish with toasted pine nuts and serve warm."]
        },
        {title:"Warak Enab",desc:"A Levantine classic of grape leaves, herbs, and gentle tang",
         img:"C:/Users/LENOVO/Desktop/yumzi/Warak-Enab.jpg",
         serves:"4 - 5", time:"2 hour", tip:"Use a plate inside the pot to keep the grape leaves tightly packed and prevent unraveling while cooking.",
         ingredients:["Filling:","1 cup rice (short or medium grain)","1 large onion, finely chopped","Ginger","¼ cup olive oil","1 tsp allspice","Salt and black pepper, to taste","½ cup chopped fresh parsley","¼ cup chopped fresh mint (optional)","Grape Leaves:","20–25 grape leaves, fresh or jarred (if jarred, rinse well)","Lemon slices (for layering and serving)","Extra olive oil for drizzling"],
         method:["Heat olive oil in a pan and sauté onion until soft. Add rice, allspice, salt, and pepper. Cook a few minutes.","Remove from heat and stir in parsley and mint. Let cool slightly.","Place a spoonful of filling on each grape leaf and roll tightly, folding in the sides.","Arrange rolls in a pot, layering with lemon slices. Cover with water and a plate to keep rolls submerged.","Simmer on low for 40–50 minutes until rice is cooked. Drizzle with olive oil before serving."]
        },
        {title:"Fatteh",desc:"A Levantine classic—chickpeas, yogurt, and golden crunch.",
         img:"C:/Users/LENOVO/Desktop/yumzi/fatteh.jpg",
         serves:"4 - 6", time:"30 min", tip:"Use stale bread for the best texture — it will soak up the tahini sauce without becoming mushy.",
         ingredients:["3 loaves of bread (hot dog buns or similar), torn into pieces","1 cup cooked chickpeas","¼ cup tahini","3 tbsp fresh lemon juice","3 cloves garlic, minced","1 hot pepper, finely chopped (optional)","olive oil"],
         method:["Toast or lightly fry the bread pieces until crisp.","In a bowl, mix tahini, lemon juice, and garlic to make a sauce. Add water if needed to thin slightly.","Layer bread in a serving dish, top with chickpeas, and drizzle with tahini sauce.","Garnish with hot pepper if desired and serve immediately."]
        },
        {title:"Nabulsi kunafa",desc:"Authentic Nablus kunafa, crispy, cheesy, and unforgettable.",
         img:"C:Users/LENOVO/Desktop/yumzi/fa266f8790d22e48d6dfcb847887b9f8.jpg",
         serves:"6 - 8",time:"1 hour", tip:"Press kataifi gently for even layers and a golden crust.",
         ingredients:["500g shredded kataifi (Kunafa dough)","250g unsalted cheese (Akkawi, Nabulsi, or mozzarella), soaked and drained","200g unsalted butter, melted","1 cup sugar","1 cup water","1 tsp lemon juice","1 tsp rose water or orange blossom water (optional)","Crushed pistachios for garnish"],
         method:["Preheat oven to 180°C (350°F).","Mix kataifi with melted butter and spread half in a greased pan.","Add cheese layer, then cover with remaining kataifi.","Bake 30–40 minutes until golden.","Boil sugar, water, lemon juice (and rose water if using) for syrup.","Pour syrup (ater) over hot Kunafa, garnish with pistachios, and serve warm."]
        },
        {title:"The Signature Cookies ",desc:"Soft, chewy cookies with melty chocolate in every bite.",
         img:"C:/Users/LENOVO/Desktop/yumzi/cookies.png",
         serves:"4 - 6",time:"1 hour", tip:"Don’t overmix the dough; it keeps the cookies soft and chewy.",
         ingredients:["½ cup (115 g) unsalted butter, melted and cooled","½ cup (100 g) light brown sugar","⅓ cup (67 g) white sugar","1 large egg","1 tbsp (15 g) vanilla extract","1¼ cups (160 g) all-purpose flour","½ tsp (2 g) baking soda","Pinch of salt","1½ cups (200 g) semi-sweet chocolate chips"],
        method:["Preheat oven to 350°F (180°C) and line a baking sheet with parchment paper.","In a bowl, mix flour, baking soda, and salt.","In another bowl, whisk melted butter with brown sugar and white sugar until smooth.","Add egg and vanilla; mix well.","Add dry ingredients to wet ingredients and mix until just combined.","Fold in chocolate chips.","Scoop about 9 cookies onto the tray, spacing them apart.","Freeze for 15 minutes.","Bake for 12 minutes, until edges are golden and centers are soft.","Cool slightly and enjoy warm"]
        },
        {title:"Mansaf",desc:"Juicy lamb smothered in rich yogurt sauce, served on fragrant rice and flatbread—a true Jordanian classic.",
         img:"C:/Users/LENOVO/Desktop/yumzi/mansaffff.png",
         serves:"6 - 8",time:"2.5 – 3 hours", tip:"Simmer the jameed sauce gently—too high heat will make it split, but low and slow keeps it creamy and silky.",
         ingredients:["1.5 kg lamb, large pieces","1 onion, bay leaves, cardamom, cinnamon, salt","200–250g jameed","4 cups basmati rice","Ghee","Turmeric or saffron","Flatbread (shrak)","Almonds & pine nuts (for garnish)"],
        method:["Boil lamb with spices until very tender; reserve broth.","Blend and gently heat jameed with broth, stirring constantly.","Add lamb to yogurt sauce and simmer gently.","Cook rice with ghee, salt, and turmeric.","Serve bread topped with rice, lamb, yogurt sauce, and nuts."]
    }
    ],
    tips:[
        {title:"Prep first",desc:"Chop and measure all ingredients before cooking."},
        {title:"Season gradually",desc:"Taste as you go for balanced flavors."},
        {title:"Control heat",desc:"Low and slow for flavor, high for searing."},
        {title:"Layer flavors",desc:"Roast, toast spices, add herbs at the end."},
        {title:"Rest before serving",desc:"Let dishes set to retain texture and taste."}
    ],
    diets:[
        {title:"Keto-Friendly Breakfast",desc:"Low-carb, high-fat meals.",img:"C:/Users/LENOVO/Desktop/yumzi/keto.jpg"}
    ],
    blogs:[
        {title:"5 Quick Healthy Snacks",desc:"Portable Protein Snacks-Fruits and Veggies-Nuts, Seeds, and Trail Mix-Whole-Grain Options and Quick Hydration + Nutrients" 
        }
    ]
};

// ===== RENDER FUNCTION =====
document.getElementById("site-name").textContent = siteData.siteName;
document.getElementById("hero-title").textContent = siteData.heroTitle;
document.getElementById("hero-subtitle").textContent = siteData.heroSubtitle;
document.getElementById("footer-name").textContent = siteData.siteName;

function renderCards(containerId, items, clickable=false){
    const container = document.getElementById(containerId);
    container.innerHTML = "";
    items.forEach(item=>{
        const div = document.createElement("div");
        div.className = "card";
        div.innerHTML = `
            ${item.img?`<img src="${item.img}" alt="${item.title}">`:''}
            <h3>${item.title}</h3>
            <p>${item.desc}</p>
        `;
        if(clickable){
            div.style.cursor = "pointer";
            div.onclick = ()=>showModal(item);
        }
        container.appendChild(div);
    });
}

// Render all sections
renderCards("recipes-container", siteData.recipes,true);
renderCards("tips-container", siteData.tips);
renderCards("diets-container", siteData.diets);
renderCards("blog-container", siteData.blogs);

// ===== MODAL FUNCTIONS =====
function showModal(recipe){
    document.getElementById("modal-title").textContent = recipe.title;

    // Serves / Time / Tip
    const modal = document.getElementById("modal");
    const existingInfo = modal.querySelector(".recipe-info");
    if(existingInfo) existingInfo.remove();
    const infoDiv = document.createElement("div");
    infoDiv.className = "recipe-info";
    infoDiv.innerHTML = `
        <p><strong>Serves:</strong> ${recipe.serves}</p>
        <p><strong>Time:</strong> ${recipe.time}</p>
        <p><strong>Tip:</strong> ${recipe.tip}</p>
    `;
    modal.insertBefore(infoDiv, modal.querySelector("#modal-ingredients"));

    // Ingredients
    const ingList = document.getElementById("modal-ingredients");
    ingList.innerHTML = "";
    recipe.ingredients.forEach(i=>{
        const li = document.createElement("li");
        li.textContent = i;
        ingList.appendChild(li);
    });

    // Method
    const methodList = document.getElementById("modal-method");
    methodList.innerHTML = "";
    recipe.method.forEach(step=>{
        const li = document.createElement("li");
        li.textContent = step;
        methodList.appendChild(li);
    });

    document.getElementById("modal-bg").style.display = "flex";
}

function closeModal(){
    document.getElementById("modal-bg").style.display = "none";
}
</script>
</body>
</html>
