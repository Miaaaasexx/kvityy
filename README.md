<section class="hero">
    <div class="hero-content">
        <div class="hero-badge">БУТІК КВІТІВ</div>

        <h1>
            Квіти найкращої<br>
            якості
        </h1>

        <p class="hero-text">
            Свіжі букети з доставкою по місту.
            Створюємо композиції для будь-якої події.
        </p>

        <div class="hero-filters">
            <select>
                <option>Оберіть квіти</option>
                <option>Троянди</option>
                <option>Тюльпани</option>
                <option>Лілії</option>
            </select>

            <select>
                <option>Оберіть нагоду</option>
                <option>День народження</option>
                <option>Весілля</option>
                <option>Без приводу</option>
            </select>
        </div>

        <a href="#catalog" class="hero-btn">
            Переглянути каталог
        </a>
    </div>

    <div class="hero-image">
        <img src="Kvity_na_pochatky.png" alt="">
    </div>
</section>
.hero{
    min-height:100vh;
    background:#f3efea;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:120px 8%;
    overflow:hidden;
    gap:50px;
}

.hero-content{
    max-width:600px;
    z-index:2;
}

.hero-badge{
    display:inline-block;
    padding:10px 18px;
    border-radius:30px;
    background:white;
    color:#e91e63;
    font-weight:600;
    margin-bottom:25px;
}

.hero h1{
    font-size:clamp(3rem,6vw,5.5rem);
    line-height:1;
    color:#6f6660;
    margin-bottom:25px;
}

.hero-text{
    font-size:1.1rem;
    color:#7a6d68;
    margin-bottom:35px;
    max-width:500px;
}

.hero-filters{
    display:flex;
    gap:15px;
    flex-wrap:wrap;
    margin-bottom:30px;
}

.hero-filters select{
    height:55px;
    min-width:220px;
    border:none;
    border-radius:12px;
    padding:0 18px;
    background:white;
    font-size:1rem;
}

.hero-btn{
    display:inline-flex;
    align-items:center;
    justify-content:center;
    height:55px;
    padding:0 30px;
    background:#e91e63;
    color:white;
    text-decoration:none;
    border-radius:12px;
    font-weight:600;
    transition:.3s;
}

.hero-btn:hover{
    transform:translateY(-2px);
}

.hero-image{
    flex:1;
    display:flex;
    justify-content:center;
}

.hero-image img{
    width:100%;
    max-width:650px;
    object-fit:contain;
}

@media(max-width:768px){

.hero{
    flex-direction:column;
    text-align:center;
    padding:100px 20px 40px;
}

.hero-content{
    max-width:100%;
}

.hero-filters{
    flex-direction:column;
}

.hero-filters select{
    width:100%;
}

.hero-image img{
    max-width:400px;
}

}
// Відкриття кастомних select

document.querySelectorAll('.custom-select-trigger').forEach(trigger => {

    trigger.addEventListener('click', () => {

        const parent = trigger.parentElement;

        document.querySelectorAll('.custom-select').forEach(item => {
            if(item !== parent){
                item.classList.remove('open');
            }
        });

        parent.classList.toggle('open');
    });

});

// Закриття при кліку поза меню

document.addEventListener('click', (e) => {

    if(!e.target.closest('.custom-select')){
        document.querySelectorAll('.custom-select').forEach(item => {
            item.classList.remove('open');
        });
    }

});

// Вибір значення

function setSelect(selectId, value){

    const select = document.getElementById(selectId);

    select.querySelector('.custom-select-trigger').innerHTML =
        value + ' <span class="arrow">▾</span>';

    select.classList.remove('open');

}

// Прокрутка до каталогу

function scrollToCatalog(){

    document
        .getElementById('catalog')
        .scrollIntoView({
            behavior: 'smooth'
        });

}

// Кнопки категорій

function filterByFlower(category){

    const cards = document.querySelectorAll('.product-card');

    cards.forEach(card => {

        if(
            category === 'all' ||
            card.dataset.category === category
        ){
            card.style.display = 'block';
        }
        else{
            card.style.display = 'none';
        }

    });

    scrollToCatalog();

}

// Пошук

const searchInput =
    document.getElementById('search-input');

if(searchInput){

    searchInput.addEventListener('input', function(){

        const value =
            this.value.toLowerCase();

        document
            .querySelectorAll('.product-card')
            .forEach(card => {

                const title =
                    card.querySelector('h3')
                    .textContent
                    .toLowerCase();

                if(title.includes(value)){
                    card.style.display = 'block';
                }
                else{
                    card.style.display = 'none';
                }

            });

    });

}
