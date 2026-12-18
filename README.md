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