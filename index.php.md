<?php
session_start();
require('dbconnect.php');


if (isset($_SESSION['id']) && $_SESSION['time'] + 3600 > time()) {
// ログインしている場合 データーを呼び込む
	$_SESSION['time'] = time();

	$sql = sprintf('SELECT * FROM members WHERE id=%d',
		mysqli_real_escape_string($db, $_SESSION['id'])
	);
	$record = mysqli_query($db, $sql) or die(mysqli_error($db));
	$member = mysqli_fetch_assoc($record);
	} else {
// ログインしていない場合　ログイン画面に飛ばす
	header('Location: login.php');
	exit();
}


// 投稿情報を記録する　POSTに情報が収納されている
if (!empty($_POST)) {
	if ($_POST['message'] != '') {
	$sql = sprintf('INSERT INTO posts SET member_id=%d, message="%s", reply_post_id=%d, created=NOW()',
		mysqli_real_escape_string($db, $member['id']),
		mysqli_real_escape_string($db, $_POST['message']),
		mysqli_real_escape_string($db, $_POST['reply_post_id'])
		);
	
	mysqli_query($db, $sql) or die(mysqli_error($db));
			header('Location: index.php');
	exit();
	}
}

// 投稿したらINDEXに戻る。投稿の重複を防ぐ 投稿を取得する
$page = $_REQUEST['page'];
if ($page == '') {
	$page = 1;
}
$page = max($page, 1);
// 最終ページを取得する
$sql = 'SELECT COUNT(*) AS cnt FROM posts';
$recordSet = mysqli_query($db, $sql);
$table = mysqli_fetch_assoc($recordSet);
$maxPage = ceil($table['cnt'] / 5);
$page = min($page, $maxPage);

$start = ($page - 1) * 5;
$start = max(0, $start);


$sql = sprintf('SELECT m.name, m.picture, p.* FROM members m, posts p WHERE m.id=p.member_id ORDER BY p.created DESC LIMIT %d, 5',
	$start
);

$posts = mysqli_query($db, $sql) or die(mysqli_error($db));


// 返信　
if (isset($_REQUEST['res'])) {
	$sql = sprintf('SELECT m.name, m.picture, p.* FROM members m, posts p WHERE m.id=p.member_id AND p.id=%d ORDER BY p.created DESC',
		mysqli_real_escape_string($db, $_REQUEST['res'])
	);
	$record = mysqli_query($db, $sql) or die(mysqli_error($db));
	$table = mysqli_fetch_assoc($record);
	$message = '@' . $table['name'] . ' ' . $table['message'];
}


// htmlspecialcharsショートカット 関数が長い場合下記のように書けばショートカット出来る
function h($value) {
	return htmlspecialchars($value, ENT_QUOTES, 'UTF-8');
}

// 本文内のURLにリンクを設定
function makeLink($value) {
	return mb_ereg_replace("(https?)(://[[:alnum:]\+\$\;\?\.%,!#~*/:@&=_-]+)", '<a href="\1\2">\1\2</a>' , $value);
}
?>


<!DOCTYPE html>
<html>
	<head>
			<title>ひとこと掲示板</title>
			<link rel="stylesheet" type="text/css" href="join/css.css">
			<link rel="stylesheet" type="text/css" href="join/css2.css">
			<meta charset="UTF-8">
	</head>
<body>

	<div id="page-2">	<section id="slick">		<div class="feedback-form">
<h3>ひとこと掲示板</h3>
			<div style="text-align: right"><a href="logout.php">ログアウト</a></div>
	<form action="" method="post">
		<dl>
			<dt><?php echo htmlspecialchars($member['name']); ?>さん、メッセージをどうぞ</dt>
		<dd>
		<textarea name="message" cols="50" rows="5"><?php echo h($message, ENT_QUOTES, 'UTF-8'); ?></textarea>
		<input type="hidden" name="reply_post_id" value="<?php echo h($_REQUEST['res'], ENT_QUOTES, 'UTF-8'); ?>" />
		</dd>
		</dl>
		</dl>
		<div>
		<p>
		<input type="submit" value="投稿する" />
		</p>
		</div>
	</form>

<?php
while($post = mysqli_fetch_assoc($posts)):
?>
	<div class="msg">

	<img src="member_picture/<?php echo h($post['picture']); ?>" width="48" height="48" alt="<?php echo h($post['name']); ?>" />

	<p><?php echo makeLink(h($post['message'])); ?><span class="name">（<?php echo h($post['name']); ?>）</span>[<a href="index.php?res=<?php echo h($post['id']); ?>">Re</a>]</p>
	<p class="day"><a href="view.php?id=<?php echo h($post['id']); ?>"><?php echo h($post['created']); ?></a>

<?php
if ($post['reply_post_id'] > 0):
?>
	<a href="view.php?id=<?php echo h($post['reply_post_id']);
?>">返信元のメッセージ</a>

<?php
endif;
?>

<?php
if ($_SESSION['id'] == $post['member_id']):
?>
	[<a href="delete.php?id=<?php echo h($post['id']); ?>" style="color: #F33;">削除</a>]
<?php
endif;
?>

</p>
</div>
<?php
endwhile;
?>

<ul class="paging">
<?php
if ($page > 1) {
?>
<li><a href="index.php?page=<?php print($page - 1); ?>">前のページへ
</a></li>
<?php
} else {
?>
<li>前のページへ</li>
<?php
}
?>
<?php
if ($page < $maxPage) {
?>
	<li><a href="index.php?page=<?php print($page + 1); ?>">次のページへ
</a></li>
<?php
} else {
?>
	<li>次のページへ</li>
<?php
}
?>
</ul>

</div></div>
</section></div>
</body></html>