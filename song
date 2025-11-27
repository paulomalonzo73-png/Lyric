<?php
//initial data
$title = "LET DOWN";
$artist = "RADIOHEAD";
$mood = "melancholic";
$bio = "A song about disappointment, alienation, and the feeling of being removed from reality, often described as a surreal disconnection from a monotonous, modern world.";

//numerical variables
$verseCount = 3;
$repeatChorus = 3;
$bridgeCount = 1;
$totalSections = $verseCount + $repeatChorus + $bridgeCount;

//type juggling
$playIndex = "1";
$playIndex += 1;
$replayMultiplier = "3";
$computedReplays = $repeatChorus * $replayMultiplier;

//nouns, verbs, and adjectives
$nouns = ["transport","motorways","tramlines","feelings","people","bottles","bug","ground","shell","juices","wings","legs","drivel","day","reaction","floor","back"];
$verbs = ["start","stop","take off","land","cling","hang","crush","grow","flow","twitch","go","get","end","know","float"];
$adjectives = ["empty","disappointed","hysterical","useless","sentimental","quiet","chemical","collapsing"];

//hooks
$hook = "Let down and hanging around";
$hookCrush = "Crushed like a bug in the ground";

//lyrics
$verse1 = ["Transport, motorways and tramlines","Starting and then stopping","Taking off and landing","The emptiest of feelings","Disappointed people","Clinging onto bottles","And when it comes","It's so, so disappointing"];
$chorus = [$hook,$hookCrush,$hook];
$verse2 = ["Shell smashed, juices flowing","Wings twitch, legs are going","Don't get sentimental","It always ends up drivel","One day, I am gonna grow wings","A chemical reaction","Hysterical and useless","Hysterical and"];
$bridge = ["Let down and hang…","Let down and hang…","Let down and hang…"];
$verse3 = ["You know, you know where you are with","You know where you are with","Floor collapsing","Floating, bouncing back","And one day, I am gonna grow wings","A chemical reaction (You know where you are)","Hysterical and useless (You know where you are)","Hysterical and (You know where you are)"];

//counts
$chorusLabel = "Chorus Replay Count: ";
$chorusLabel .= $computedReplays;
?>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>LET DOWN</title>
<style>
    body {
        font-family: monospace;
        background-color: #1a1a1a;
        color: #e0e0e0;
        padding: 20px;
        max-width: 650px;
        margin: auto;
    }
    h1 { color: #3498db; }
    h2 { color: #2ecc71; }
    h3 { color: #f1c40f; }
    hr { border-color: #555; }

    pre { 
        background-color: #2c3e50; 
        padding: 10px; 
        border-radius: 5px;
        white-space: pre-wrap; 
    }
</style>
</head>
<body>

<?php echo "<h1>{$title}</h1>"; ?>
<?php echo "<h2>by {$artist}</h2>"; ?>
<?php echo "<p><em>Mood: {$mood}</em></p>"; ?>
<?php echo "<p><strong>Total Sections:</strong> {$totalSections}</p>"; ?>
<?php echo "<p><strong>{$chorusLabel}</strong> • Play index now at {$playIndex}</p>"; ?>
<hr>

<h3>Verse 1</h3>
<div class="verse">
    <?php foreach ($verse1 as $line) { echo "<p>{$line}</p>"; } ?>
</div>

<h3>Chorus</h3>
<div class="chorus">
    <?php foreach ($chorus as $line) { echo "<p>{$line}</p>"; } ?>
</div>

<h3>Verse 2</h3>
<div class="verse">
    <?php foreach ($verse2 as $line) { echo "<p>{$line}</p>"; } ?>
</div>

<h3>Chorus</h3>
<div class="chorus">
    <?php foreach ($chorus as $line) { echo "<p>{$line}</p>"; } ?>
</div>

<h3>Bridge</h3>
<div class="bridge">
    <?php foreach ($bridge as $line) { echo "<p>{$line}</p>"; } ?>
</div>

<h3>Verse 3</h3>
<div class="verse">
    <?php foreach ($verse3 as $line) { echo "<p>{$line}</p>"; } ?>
</div>

<h3>Chorus</h3>
<div class="chorus">
    <?php foreach ($chorus as $line) { echo "<p>{$line}</p>"; } ?>
</div>

<hr>
<p><em>Background:</em> <?php echo $bio; ?></p>

</body>
</html>
