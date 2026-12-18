# Qiymətİzi — real kataloq sinxronizasiyası

## Hazırkı vəziyyət

- Demo məhsullar və süni qiymət tarixçəsi yaradılmır.
- Mağazanın göstərdiyi köhnə qiymət təkbaşına real endirim sübutu sayılmır.
- Avtomatik kataloq sinxronizasiyası hazırda yalnız Baku Electronics üçün aktivdir.
- Baku Electronics üçün açıq kateqoriya səhifələrindən məhsul URL-ləri növbəli şəkildə tapılır: smartfonlar, noutbuklar, televizorlar və paltaryuyan maşınlar.
- Məhsul qiyməti yalnız məhsul səhifəsində tanınan strukturlaşdırılmış məlumatdan oxunarsa bazaya yazılır.
- Kontakt, İrşad, Bytelecom və Soliton üçün işlək və istifadəsinə icazə verilən feed/API və ya uyğun açıq mənbə təsdiqlənməyib; onlar aktiv deyil.

## XAMPP-də işə salma

1. Mövcud `qiymetizi` MySQL bazasının ehtiyat nüsxəsini götür.
2. PHP-də `curl` və `dom` uzantılarının aktiv olduğunu yoxla.
3. Faylı `C:\\xampp\\htdocs\\qiymetizi\\qiymetizi_auto2-v2.php` yoluna yerləşdir.
4. Brauzerdə admin panelə daxil ol və Scraper bölməsində əvvəlcə bir dəfə əl ilə sınaq apar.
5. Sinxronizasiya yalnız mağazanın istifadə şərtləri və məlumatların təkrar istifadəsinə dair icazə yoxlanıldıqdan sonra başladılmalıdır. CAPTCHA, giriş məhdudiyyəti, anti-bot və robots.txt qaydaları keçilmir.

## Windows Task Scheduler ilə gündəlik sinxronizasiya

Yalnız mağazanın şərtləri avtomatik kataloq yoxlamasına və məlumatların istifadəsinə icazə verirsə:

- Program/script: `C:\\xampp\\php\\php.exe`
- Add arguments: `"C:\\xampp\\htdocs\\qiymetizi\\qiymetizi_auto2-v2.php" --sync-all --permission-confirmed --limit=300`
- Start in: `C:\\xampp\\htdocs\\qiymetizi`
- Trigger: Daily, məsələn 03:00.

`--permission-confirmed` parametrini yalnız mağazanın qaydalarını şəxsən yoxlayıb lazımi icazənin olduğunu təsdiqlədikdən sonra istifadə et. İlk işə salınmadan sonra PHP konsolundakı yeni/yenilənən/buraxılan saylarını və xətaları yoxla.

## Vacib qeydlər

- İlk sinxronizasiya bütün kataloqu bir anda idxal etmir. URL-lər növbəli səhifələrdən kəşf edilir və emal limitinə uyğun hissə-hissə işlənir.
- Məhsul səhifəsində etibarlı qiymət tapılmasa, məhsul qiymətlə birlikdə uydurulmur; növbədə buraxılmış kimi qeyd edilir.
- Eyni məhsulun mağazalar arasında uyğunlaşdırılması hazırda normallaşdırılmış ada əsaslanır. Model/GTIN əsasında daha dəqiq uyğunlaşdırma növbəti mərhələdə genişləndiriləcək.
- Bu inteqrasiya hələ real XAMPP mühitində sınaqdan keçirilməyib. İlk testdən əvvəl DB backup götür və scraper hesabatını yoxla.

## Presentation demo catalogue

The admin panel includes a **Demo kataloq** tab. After backing up the `qiymetizi` database in phpMyAdmin:

1. Open `http://localhost/qiymetizi/qiymetizi_auto2-v2.php?page=admin&tab=demo`.
2. Sign in to the admin panel.
3. Review the warning, tick the confirmation checkbox, and click **240 demo məhsulu yarat və kataloqu əvəz et**.
4. The generator creates 60 smartphones, 60 laptops, 60 TVs and 60 washing machines, with specifications, sample AZN prices, three price offers per product and simulated 14-day price history.

This action replaces the existing product catalogue and cascades deletion to related offers, price history and alerts. All generated records are marked as demo and compared across three separate simulated demo sources. None represents a real retailer. They are not real retailer listings, stock or prices. Do not present the simulated prices as live offers.
