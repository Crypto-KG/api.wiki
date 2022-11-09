# Welcome to the CryptoKG API

<h2>Регистрация лида</h2>
<ol>
  <li>Предоставьте IP адреса серверов с которых будут отправляться лиды для добавления в вайтлист</li>
  <li>Придумайте юзернейм для своего аффилейта[ов] в формате Источник_Команда_Язык, например: Google_DreamTeam_EN</li>
  <li>Запросите токен доступа</li>
  <li>Отправьте POST запрос на эндпоинт <code>https://crm.cryptokg.io/api/v2/clients/create</code> в формате JSON, как показано ниже</li>
</ol>
<pre><code>
{
  "email": "", 
  "password": "",
  "first_name": "",
  "last_name": "",
  "phone": "",
  "country_code": "",
  "token": "",
  "offer": "",
  "comment": "",
  "click_id": "",
  "postback_url": ""
}
</code></pre>

<p>В поле <code>token</code> указываем значение которое выдал представитель техотдела заказчика. В поле <code>offer</code> - юзернейм аффилейта. <code>country_code</code> - Двухбуквенный индекс страны, например US.</p>

<p>В поле <code>comment</code> пишем все дополнительные, не стандартизированные параметры, можно в формате HTML</p>

<p>Поля <code>click_id</code> и <code>postback_url</code> не обязательны, их заполняем если хотим получать оповещение об депозите. Так в поле <code>click_id</code> пишем id лида в трекере, а в <code>postback_url</code> адрес на который следует отправить запрос</p>

<p>Поле <code>password</code> хардкодим или генерируем. Этот пароль будет отправлен лиду на email и с ним он сможет выполнить вход в систему</p>

<h3>Пример реализации на PHP:</h3>
<pre><code>
/** If the site sends data in JSON format */

// $data = file_get_contents('php://input');
// $payload = json_decode($data, true);
//
// $payload['password'] = "sTronGP@ssword99";
// $payload['country_code'] = "CA";
// $payload['token'] = "abcoz5egy8kmjtrslb67a5";
// $payload['offer'] = "Google_DreamTeam_EN";
// $payload['comment'] = $_SERVER['HTTP_HOST'];
// $payload['click_id'] = "ervmc635b0a9c0005b67f";
// $payload['pstback_url'] = "https://123.27.193.198/be28ad5/postback";

/** Else */

$payload = [
&nbsp; 'email' => $_POST['email'],
&nbsp; 'password' => "sTronGP@ssword99",
&nbsp; 'first_name' => $_POST['first_name'],
&nbsp; 'last_name' => $_POST['last_name'],
&nbsp; 'phone' => $_POST['phone'],
&nbsp; 'country_code' => 'CA',
&nbsp; 'token' => "abcoz5egy8kmjtrslb67a5",
&nbsp; 'offer' => "Google_DreamTeam_EN",
&nbsp; 'comment' => $_SERVER['HTTP_HOST'],
&nbsp; 'click_id' => "ervmc635b0a9c0005b67f",
&nbsp; 'postback_url' => "https://123.27.193.198/be28ad5/postback"
];

$curl = curl_init();

try {
&nbsp; $curl = curl_init();

&nbsp; curl_setopt_array($curl, [
&nbsp; &nbsp; CURLOPT_URL => "https://crm.cryptokg.io/api/v2/clients/create",
&nbsp; &nbsp; CURLOPT_RETURNTRANSFER => true,
&nbsp; &nbsp; CURLOPT_ENCODING => '',
&nbsp; &nbsp; CURLOPT_MAXREDIRS => 10,
&nbsp; &nbsp; CURLOPT_TIMEOUT => 0,
&nbsp; &nbsp; CURLOPT_FOLLOWLOCATION => true,
&nbsp; &nbsp; CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
&nbsp; &nbsp; CURLOPT_CUSTOMREQUEST => 'POST',
&nbsp; &nbsp; CURLOPT_POSTFIELDS => json_encode($payload),
&nbsp; &nbsp; CURLOPT_HTTPHEADER => [
&nbsp; &nbsp; &nbsp; "Content-Type: application/json",
&nbsp; &nbsp; ],
&nbsp; ));

&nbsp; $response = curl_exec($curl);
&nbsp; curl_close($curl);

&nbsp; if (empty($response)) {
&nbsp; &nbsp; throw new \ErrorException("Can't make request");
&nbsp; }

&nbsp; print_r($response);
} catch (\ErrorException $exc) {
&nbsp; http_response_code(400);
}

?>
</code></pre>

<h3>Запрос статусов лидов</h3>
<p>Отправьте GET запрос на эндпоинт <code>https://crm.cryptokg.io/api/v2/leads</code> с параметрами: <code>token</code>, <code>from</code>, <code>to</code>. Также можно указать количество клиентов на страницу с помощью параметра <code>per_page</code> и номер страницы - параметр <code>page</code> Если параметр <code>to</code> не указан, то в результате будут все записи до текущего момента</p>

<h4>Пример:</h4>
<code>https://crm.cryptokg.io/api/v2/leads?token=abcoz5egy8kmjtrslb67a5&from=2022-10-01&to=2022-11-01&per_page=50&page=1</code>
<p>Ответ будет содержать имена и статусы клиентов, был ли депозит и дата депозита</p>

<h4>Пример ответа:</h4>
<pre><code>
{
  "status": "success",
  "total": 2,
  "data": [
    {
      "id": 100500,
      "email": "blanka@gmail.com",
      "status": "wrong_number",
      "offer": "Google_DreamTeam_EN",
      "name": "Gallina Blanka",
      "is_ftd": "no",
      "created_at": "2022.11.09 11:15:55"
    },
    {
      "id": 100555,
      "email": "obi@kenobi.com",
      "status": "deposit",
      "offer": "Google_DreamTeam_EN",
      "name": "Obi-Wan Kenobi",
      "is_ftd": "yes",
      "ftd_date": "2022.11.09 11:30:15",
      "created_at": "2022.11.09 11:15:55"
    },
  ]
}
</code></pre>