Welcome to the bubble wiki!
<؟ php
$ servername = "localhost" ؛
اسم المستخدم $ = "الجذر" ؛
كلمة مرور دولار = "" ؛
$ dbname = "Wallstant" ؛

يحاول 
    {
    $ conn = PDO جديد  ( "mysql: host = $ servername؛ dbname = $ dbname؛ charset = utf8mb4" ، $ username ، $ password )؛
    $ conn -> setAttribute ( PDO :: ATTR_ERRMODE ، PDO :: ERRMODE_EXCEPTION ) ؛
    }
catch ( استثناء PDO  $ e )
    {
    صدى  "فشل الاتصال:" . $ e -> getMessage () ؛
    }
// ========================= تكوين اللغات ==================== ============
error_reporting ( E_NOTICE ^ E_ALL )؛
إذا ( is_file ( ' home.php ' )) {
    مسار $ = "" ؛
} elseif ( is_file ( '../home.php' )) {
    المسار $ =   "../" ؛
} elseif ( is_file ( '../../home.php' )) {
    المسار $ =   "../../" ؛
}
include_once  $ المسار . "langs / set_lang.php" ؛
// ================================= تم التحقق من نمط شارة المستخدم 
$ checkUser = "<span style = 'color: # 03A9F4؛' data-toggle = 'tooltip' data-placement = 'top' title = '" . lang ( "Verified_page" ). "'class =' ​​fa fa-check -ائرة checkUser '> </span>" ؛
// ================================ تحقق من وجود المستخدم أم لا (للحساب الذي تمت إزالته).
$ usrSessID = $ _SESSION [ 'id' ] ؛
$ usrRemovedAcc = $ كون -> إعداد ( "معرف اختر من الاشتراك WHERE ID =: usrSessID" )؛
$ usrRemovedAcc -> bindParam ( ': usrSessID' ، $ usrSessID ، PDO :: PARAM_INT )؛
$ usrRemovedAcc -> تنفيذ () ؛
$ $ usrRemovedAccCount = $ usrRemovedAcc -> ROWCOUNT ()؛
إذا ( isset ( $ usrSessID )) {
	إذا ( $ $ usrRemovedAccCount < 1 ) {
		session_destroy () ،
	}
}
؟>