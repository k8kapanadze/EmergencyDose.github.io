<!DOCTYPE html>
<html lang="ka">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CMC Emergency – მედიკამენტები</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f5f5f5;
            margin: 0;
            padding: 20px;
        }
        h1 { 
            text-align: center; 
            margin-bottom: 20px;
        }
        h2 {
            margin-top: 30px;
        }
        .container { 
            max-width: 800px; 
            margin: auto; 
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0,0,0,0.1);
        }
        .form input {
            width: 100%; 
            padding: 10px; 
            margin: 6px 0;
            border: 1px solid #ccc; 
            border-radius: 5px;
            box-sizing: border-box;
        }
        button {
            width: 100%; 
            padding: 12px; 
            background: black; 
            color: white;
            border: none; 
            border-radius: 5px; 
            cursor: pointer;
            font-size: 16px;
            margin-top: 10px;
        }
        button:hover { 
            opacity: 0.8; 
        }
        #search {
            width: 100%; 
            padding: 12px; 
            margin-bottom: 15px;
            border-radius: 5px; 
            border: 1px solid #aaa;
            font-size: 16px;
            box-sizing: border-box;
        }
        .card {
            background: white; 
            padding: 15px; 
            margin: 12px 0;
            border-radius: 7px; 
            border-left: 6px solid #d32f2f;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            transition: transform 0.2s;
        }
        .card:hover {
            transform: translateY(-3px);
        }
        strong {
            font-size: 1.3em;
            color: #d32f2f;
        }
        @media (max-width: 600px) {
            body { padding: 10px; }
            .container { padding: 15px; }
        }
    </style>
</head>
<body>
    <h1>CMC Emergency – მედიკამენტების სია</h1>
    <div class="container">
        <input type="text" id="search" placeholder="ძებნა: სახელით ან ჩვენებით...">
        
        <h2>მედიკამენტის დამატება</h2>
        <div class="form">
            <input id="name" placeholder="მედიკამენტი (სახელი)">
            <input id="indication" placeholder="ჩვენება">
            <input id="site" placeholder="გაკეთების ადგილი (IV, IM, SC...)">
            <input id="dilution" placeholder="განზავება (მლ, სითხე)">
            <input id="side" placeholder="გვერდითი ეფექტები">
            <button onclick="addMedication()">+ დამატება</button>
        </div>
        
        <h2>სრული სია</h2>
        <div id="list"></div>
    </div>

    <script>
        let meds = JSON.parse(localStorage.getItem("meds") || "[]");

        function display() {
            const list = document.getElementById("list");
            const s = document.getElementById("search").value.toLowerCase();
            list.innerHTML = "";
            
            if (meds.length === 0) {
                list.innerHTML = `<p style="text-align:center; color:#888; padding:20px;">ჯერ არ არის დამატებული მედიკამენტები</p>`;
                return;
            }

            meds
                .filter(m => 
                    m.name.toLowerCase().includes(s) ||
                    m.indication.toLowerCase().includes(s)
                )
                .forEach(m => {
                    list.innerHTML += `
                        <div class="card">
                            <strong>${m.name || 'უსახელო'}</strong><br><br>
                            <b>ჩვენება:</b> ${m.indication || '-'}<br>
                            <b>გაკეთების ადგილი:</b> ${m.site || '-'}<br>
                            <b>განზავება:</b> ${m.dilution || '-'}<br>
                            <b>გვერდითი ეფექტი:</b> ${m.side || '-'}
                        </div>
                    `;
                });
        }

        function addMedication() {
            const med = {
                name:       document.getElementById("name").value.trim(),
                indication: document.getElementById("indication").value.trim(),
                site:       document.getElementById("site").value.trim(),
                dilution:   document.getElementById("dilution").value.trim(),
                side:       document.getElementById("side").value.trim()
            };

            if (!med.name) {
                alert("⚠️ მიუთითე მედიკამენტის სახელი!");
                return;
            }

            meds.push(med);
            localStorage.setItem("meds", JSON.stringify(meds));

            // გასუფთავება
            document.querySelectorAll(".form input").forEach(i => i.value = "");
            
            display();
        }

        // ძებნა რეალურ დროში
        document.getElementById("search").addEventListener("input", display);
        
        // გვერდის ჩატვირთვისას აჩვენოს არსებული მედიკამენტები
        display();
    </script>
</body>
</html>
