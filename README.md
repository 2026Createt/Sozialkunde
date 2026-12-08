<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sozialkunde Referat: Jugendkriminalität, Gruppenzwang & falsche Freunde</title>
    <style>
        /* Grundlegende Einstellungen für einen realistischen Papier- und Notizblock-Look */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: #dcd9d0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #1f2328;
            line-height: 1.75;
            padding: 25px 15px;
        }

        /* Das Notizblock-Blatt */
        .notizblock {
            max-width: 880px;
            margin: 0 auto;
            background-color: #fffef9;
            /* Kariertes Papier-Muster mit CSS-Gradients */
            background-image: 
                linear-gradient(to right, rgba(160, 185, 210, 0.28) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(160, 185, 210, 0.28) 1px, transparent 1px);
            background-size: 24px 24px;
            border: 1px solid #c4c0b6;
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.14);
            position: relative;
            /* Linker Rand groß genug für die rote Randlinie */
            padding: 45px 45px 60px 85px;
            border-radius: 3px;
        }

        /* Die klassische rote Randlinie links */
        .notizblock::before {
            content: "";
            position: absolute;
            top: 0;
            bottom: 0;
            left: 62px;
            width: 2px;
            background-color: #d9534f;
        }

        /* Lochung am linken Rand (dezent und realistisch) */
        .lochung {
            position: absolute;
            left: 20px;
            width: 22px;
            height: 22px;
            background-color: #dcd9d0;
            border-radius: 50%;
            box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.25);
        }
        .loch-1 { top: 12%; }
        .loch-2 { top: 37%; }
        .loch-3 { top: 63%; }
        .loch-4 { top: 88%; }

        /* Kopfbereich des Referats (wie oben auf einem Schulblatt) */
        .blatt-kopf {
            border-bottom: 2px solid #2c3e50;
            padding-bottom: 18px;
            margin-bottom: 30px;
        }

        .fach-info {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            font-size: 0.95rem;
            color: #4a5568;
            font-weight: 600;
            margin-bottom: 10px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        h1 {
            font-size: 1.95rem;
            color: #111827;
            line-height: 1.3;
            margin-bottom: 8px;
        }

        .untertitel {
            font-size: 1.05rem;
            color: #374151;
            font-style: italic;
        }

        /* Inhaltsverzeichnis / Gliederung für den schnellen Überblick beim Vortragen */
        .gliederung {
            background-color: rgba(243, 244, 246, 0.85);
            border: 1px solid #cbd5e1;
            border-left: 4px solid #2b6cb0;
            padding: 16px 22px;
            margin-bottom: 35px;
            border-radius: 2px;
        }

        .gliederung h2 {
            font-size: 1.15rem;
            margin-top: 0;
            margin-bottom: 10px;
            border: none;
            color: #1e3a8a;
        }

        .gliederung ol {
            margin-left: 22px;
            font-size: 0.98rem;
        }

        .gliederung li {
            margin-bottom: 4px;
        }

        .gliederung a {
            color: #1f2937;
            text-decoration: none;
            font-weight: 500;
        }

        .gliederung a:hover {
            text-decoration: underline;
            color: #1d4ed8;
        }

        /* Abschnitte und Überschriften */
        section {
            margin-bottom: 42px;
        }

        h2 {
            font-size: 1.45rem;
            color: #1a202c;
            border-bottom: 2px solid #cbd5e0;
            padding-bottom: 6px;
            margin-bottom: 16px;
            margin-top: 10px;
        }

        h3 {
            font-size: 1.15rem;
            color: #2d3748;
            margin-top: 20px;
            margin-bottom: 8px;
        }

        p {
            margin-bottom: 16px;
            font-size: 1.05rem;
            text-align: left;
        }

        /* Textmarker-Hervorhebungen */
        .marker-gelb {
            background-color: rgba(254, 240, 138, 0.85);
            padding: 1px 4px;
            border-radius: 2px;
            font-weight: 600;
        }

        .marker-rot {
            background-color: rgba(254, 202, 202, 0.75);
            padding: 1px 4px;
            border-radius: 2px;
            font-weight: 600;
        }

        /* Zwischen-Infos & "Mal ehrlich"-Kästen */
        .einschub {
            background-color: #fffbeb;
            border: 1px solid #f59e0b;
            border-left: 5px solid #d97706;
            padding: 15px 20px;
            margin: 22px 0;
            border-radius: 2px;
        }

        .einschub-titel {
            display: block;
            font-weight: 700;
            color: #b45309;
            margin-bottom: 6px;
            font-size: 1rem;
            text-transform: uppercase;
            letter-spacing: 0.4px;
        }

        .einschub p:last-child {
            margin-bottom: 0;
        }

        /* Infokasten für Fakten / Rechtliches */
        .fakt-box {
            background-color: #eff6ff;
            border: 1px solid #93c5fd;
            border-left: 5px solid #2563eb;
            padding: 15px 20px;
            margin: 22px 0;
            border-radius: 2px;
        }

        .fakt-titel {
            display: block;
            font-weight: 700;
            color: #1e40af;
            margin-bottom: 6px;
            font-size: 1rem;
        }

        .fakt-box p:last-child {
            margin-bottom: 0;
        }

        /* Aufzählungslisten */
        ul.checkliste {
            margin: 14px 0 20px 24px;
        }

        ul.checkliste li {
            margin-bottom: 10px;
            font-size: 1.03rem;
        }

        /* Schritt-für-Schritt-Kästen für Punkt 4 */
        .schritt-liste {
            border-left: 3px solid #64748b;
            padding-left: 20px;
            margin: 20px 0;
        }

        .schritt {
            margin-bottom: 18px;
        }

        .schritt-nummer {
            font-weight: 700;
            color: #0f172a;
            display: block;
            margin-bottom: 4px;
            font-size: 1.08rem;
        }

        /* Vergleichstabelle Positiv vs. Negativ */
        .vergleich-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin: 22px 0;
        }

        .spalte-positiv {
            background-color: rgba(236, 253, 245, 0.9);
            border: 1px solid #6ee7b7;
            border-top: 4px solid #059669;
            padding: 18px;
            border-radius: 2px;
        }

        .spalte-negativ {
            background-color: rgba(254, 242, 242, 0.9);
            border: 1px solid #fca5a5;
            border-top: 4px solid #dc2626;
            padding: 18px;
            border-radius: 2px;
        }

        .spalte-positiv h3 {
            color: #065f46;
            margin-top: 0;
            border-bottom: 1px solid #a7f3d0;
            padding-bottom: 6px;
        }

        .spalte-negativ h3 {
            color: #991b1b;
            margin-top: 0;
            border-bottom: 1px solid #fecaca;
            padding-bottom: 6px;
        }

        .spalte-positiv ul, .spalte-negativ ul {
            margin-left: 18px;
            margin-top: 10px;
        }

        .spalte-positiv li, .spalte-negativ li {
            margin-bottom: 10px;
            font-size: 0.98rem;
        }

        /* Abschluss-Box */
        .abschluss-box {
            background-color: rgba(248, 250, 252, 0.95);
            border: 2px solid #334155;
            padding: 22px 25px;
            margin-top: 20px;
            border-radius: 2px;
        }

        /* Responsive Anpassung für kleinere Bildschirme / Smartphones */
        @media (max-width: 720px) {
            body {
                padding: 10px 6px;
            }
            .notizblock {
                padding: 30px 20px 40px 48px;
            }
            .notizblock::before {
                left: 34px;
            }
            .lochung {
                left: 8px;
                width: 16px;
                height: 16px;
            }
            h1 {
                font-size: 1.5rem;
            }
            .vergleich-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Druckansicht (falls das Blatt ausgedruckt wird) */
        @media print {
            body {
                background: none;
                padding: 0;
            }
            .notizblock {
                box-shadow: none;
                border: none;
                max-width: 100%;
            }
        }
    </style>
</head>
<body>

    <div class="notizblock">
        <!-- Lochung wie bei einem Collegeblock -->
        <div class="lochung loch-1"></div>
        <div class="lochung loch-2"></div>
        <div class="lochung loch-3"></div>
        <div class="lochung loch-4"></div>

        <!-- Kopfbereich -->
        <header class="blatt-kopf">
            <div class="fach-info">
                <span>Fach: Sozialkunde &bull; Klasse 8</span>
                <span>Thema: Jugendkriminalität &amp; Peer-Group</span>
            </div>
            <h1>Jugendkriminalität, Gruppenzwang und falsche Freunde – und wie schlimm es wirklich werden kann</h1>
            <p class="untertitel">Vortragsmanuskript &amp; Übersicht – ehrlich, direkt und aus eigener Erfahrung</p>
        </header>

        <!-- Gliederung zur Orientierung beim Vortrag -->
        <nav class="gliederung">
            <h2>Meine Gliederung für heute:</h2>
            <ol>
                <li><a href="#punkt1">Einleitung &amp; meine eigene Meinung: Warum fängt alles im Umfeld an?</a></li>
                <li><a href="#punkt2">Wie erkenne ich falsche Freunde und falsche soziale Kontakte?</a></li>
                <li><a href="#punkt3">Was machen falsche Freunde mit deinem Kopf, deinen Gefühlen und deinem Alltag?</a></li>
                <li><a href="#punkt4">Schritt für Schritt: Was passiert, wenn falsche Freunde dich leiten?</a></li>
                <li><a href="#punkt5">Ehrlich gesagt: Meine eigenen Beispiele und Erfahrungen</a></li>
                <li><a href="#punkt6">Direkter Vergleich: Echte Freunde vs. falsche soziale Kontakte</a></li>
                <li><a href="#punkt7">Abschluss und ein paar wichtige Worte an euch alle</a></li>
            </ol>
        </nav>

        <!-- PUNKT 1 -->
        <section id="punkt1">
            <h2>1. Einleitung &amp; Eigene Meinung: Warum fängt alles bei den Freunden an?</h2>
            
            <p>Wenn wir im Unterricht über das Thema „Jugendkriminalität“ reden, denken die meisten sofort an irgendwelche krassen Schlagzeilen aus den Nachrichten: Schlägereien am Bahnhof, Ladendiebstahl, Sachbeschädigung, Drogen oder Ärger mit der Polizei. Und viele denken sich dann automatisch: <em>„Sowas passiert nur irgendwelchen komplett abgestürzten Leuten, mit mir hat das überhaupt nichts zu tun.“</em></p>

            <p>Genau das ist aber der größte Denkfehler. Fast niemand wacht morgens auf und sagt sich: „Heute fange ich mal an, kriminell zu werden oder mein Leben vor die Wand zu fahren.“ In der Realität fängt das fast immer viel leiser und unauffälliger an – nämlich in der sogenannten <strong>Peer-Group</strong>. Also in genau dem Freundeskreis, mit dem wir nach der Schule abhängen, auf dem Schulhof stehen, abends draußen sind oder auf WhatsApp, Snapchat und Insta schreiben. In unserem Alter, hier in der 8. Klasse, sind Freunde oft wichtiger als Eltern oder Lehrer. Man will dazugehören, man will anerkannt werden und man will auf keinen Fall derjenige sein, der ausgeschlossen wird.</p>

            <div class="einschub">
                <span class="einschub-titel">Mal ehrlich zwischendurch:</span>
                <p>Überlegt mal kurz für euch selbst: Wie oft habt ihr schon über etwas gelacht oder bei etwas mitgemacht, obwohl ihr es innerlich eigentlich gar nicht so witzig oder richtig fandet – einfach nur, damit die anderen euch nicht für uncool oder langweilig halten? Genau da fängt Gruppenzwang nämlich schon an.</p>
            </div>

            <h3>Meine ganz klare eigene Meinung dazu:</h3>
            <p>Ich sage euch ganz ehrlich und direkt, wie ich das sehe: <span class="marker-gelb">Man muss extrem gut aufpassen, welche Freunde man hat und wen man wirklich nah in sein Leben lässt.</span> Viele in unserem Alter nehmen das viel zu locker. Die denken sich: „Ach, sind doch nur Leute zum Chillen, ist doch nicht so schlimm.“ Aber genau das stimmt nicht. Dein Umfeld zieht dich immer mit – entweder nach oben, sodass du dich weiterentwickelst, Spaß hast und ein gutes Leben führst, oder eben komplett nach unten.</p>

            <p>Ich bin der festen Überzeugung: Wenn man sich bei Freunden unwohl fühlt, wenn man merkt, dass man sich ständig verstellen muss, um akzeptiert zu werden, oder wenn man jedes Mal ein komisches Gefühl im Bauch hat, bevor man sich mit ihnen trifft – <strong>dann hat man jederzeit das Recht, diese Freundschaft zu beenden.</strong> Und man sollte es dann auch wirklich durchziehen.</p>

            <p>Viele bleiben aus Angst allein zu sein bei den falschen Leuten. Aber ganz ehrlich: <span class="marker-rot">Lieber ziehst du früh einen klaren Schlussstrich und stehst mal eine Zeit lang alleine da, als dass du bleibst und dich von diesen Leuten komplett kaputtmachen lässt.</span> Niemand schuldet einer Gruppe seine Zukunft, seine Gesundheit oder seine Freiheit, nur um „dazuzugehören“.</p>
        </section>

        <!-- PUNKT 2 -->
        <section id="punkt2">
            <h2>2. Wie erkenne ich falsche Freunde und falsche soziale Kontakte?</h2>

            <p>Das Problem bei falschen Freunden ist: Sie laufen nicht mit einem Schild auf der Stirn herum, auf dem steht „Achtung, ich ziehe dich runter“. Im Gegenteil. Am Anfang merkt man es meistens gar nicht, und genau das macht die Sache so gefährlich.</p>

            <p>Wenn du neu in eine Gruppe kommst oder jemanden kennenlernst, sind genau diese Leute am Anfang oft extrem lustig, offen und cool. Sie geben dir sofort das Gefühl, dass du voll dazugehörst. Sie nehmen dich überall mit hin, machen dir Komplimente, verteidigen dich vielleicht sogar vor anderen und tun so, als würden sie zu hundert Prozent hinter dir stehen. Gerade wenn man vielleicht gerade Stress zu Hause hat, in der Schule nicht so klarkommt oder sich einsam fühlt, fühlt sich das erstmal richtig gut an. Man denkt: <em>„Endlich Leute, die mich verstehen und bei denen ich wer bin.“</em></p>

            <p>Aber mit der Zeit – oft erst nach Wochen oder Monaten – kippt das Ganze, und die Maske fällt langsam ab. Wenn man genau hinschaut, gibt es ganz klare Warnsignale, an denen man falsche Freunde erkennt:</p>

            <ul class="checkliste">
                <li><strong>Sie akzeptieren kein „Nein“:</strong> Wenn du sagst „Ich will das nicht“, „Ich trinke heute nichts“ oder „Ich mache da nicht mit“, lassen sie es nicht einfach gut sein. Sie bohren weiter, nerven dich, reden auf dich ein oder sagen Sätze wie „Stell dich nicht so an“ oder „Bist du ein Schisser?“.</li>
                <li><strong>Sie lachen dich aus oder machen dich vor anderen klein:</strong> Sobald andere Leute dabei sind, machen sie Witze auf deine Kosten. Deine Meinung wird lächerlich gemacht, deine Grenzen werden nicht ernst genommen.</li>
                <li><strong>Sie reden hinter deinem Rücken schlecht über dich:</strong> Wenn du mal nicht dabei bist, wird gelästert. Geheimnisse, die du ihnen im Vertrauen erzählt hast, werden plötzlich als Witz oder Druckmittel weitergetragen.</li>
                <li><strong>Sie drehen die Schuld immer auf dich:</strong> Wenn etwas schiefgeht oder du sagst, dass dich etwas verletzt hat, bist am Ende trotzdem du der Dumme. Sie verdrehen die Situation so lange, bis du dich selbst dafür entschuldigst, dass sie dich schlecht behandelt haben.</li>
                <li><strong>Wenn es ernst wird, sind sie plötzlich weg:</strong> Das ist der allerdeutlichste Punkt. Solange es um Party, Quatschmachen oder Angeberei geht, sind alle da. Aber sobald Ärger droht – wenn der Lehrer kommt, wenn die Eltern davon erfahren oder wenn die Polizei vor der Tür steht –, lässt dich jeder einzelne im Stich. Plötzlich will es niemand gewesen sein und du stehst ganz allein mit den Konsequenzen da.</li>
            </ul>

            <div class="fakt-box">
                <span class="fakt-titel">Wichtige Zwischen-Info: Was macht echte Loyalität aus?</span>
                <p>Loyalität bedeutet nicht, gemeinsam Scheiße zu bauen und danach zu schweigen. Echte Loyalität bedeutet, dass ein Freund dich davon abhält, einen riesigen Fehler zu machen – selbst wenn du in dem Moment vielleicht sauer auf ihn bist. Ein falscher Freund feuert dich an, weil ihm egal ist, was danach mit dir passiert.</p>
            </div>
        </section>

        <!-- PUNKT 3 -->
        <section id="punkt3">
            <h2>3. Was machen falsche Freunde und falscher Umgang mit dir?</h2>

            <p>Viele denken, das Schlimmste an falschem Umgang wäre vielleicht mal eine schlechte Note oder ein bisschen Ärger zu Hause. Aber wenn man länger in so einem Umfeld bleibt, verändert das einen komplett – im Kopf, bei den Gefühlen und im ganzen Alltag. Es frisst dich von innen heraus auf, ohne dass du es am Anfang merkst.</p>

            <h3>Was in deinem Kopf passiert:</h3>
            <p>Dein eigener Kompass für Richtig und Falsch geht kaputt. Dinge, bei denen du vor einem halben Jahr noch gesagt hättest „Das geht gar nicht, sowas mache ich niemals“, fangen plötzlich an, normal zu wirken. Wenn alle um dich herum klauen, beleidigen, Sachen kaputtmachen oder irgendwelche Substanzen nehmen, verschiebt sich deine eigene Grenze immer weiter. Du stumpfst ab. Gleichzeitig bist du gedanklich nur noch damit beschäftigt, wie du vor der Gruppe gut dastehst und bloß keinen Fehler machst, damit sie dich nicht fallen lassen.</p>

            <h3>Was mit deinen Gefühlen passiert:</h3>
            <p>Auch wenn man nach außen hin auf hart, cool oder locker macht: Innerlich hast du ständig Stress und Druck. Du schläfst schlechter, weil dein Kopf abends nicht mehr abschaltet. Du hast immer öfter dieses eklige Gefühl im Bauch – Angst davor, dass etwas auffliegt, Angst davor, wieder zu etwas gedrängt zu werden, oder einfach das Gefühl, dass du dich selbst kaum noch im Spiegel erkennst. <span class="marker-rot">Aus dem ursprünglichen „Wir haben doch nur Spaß“ wird ein Dauerzustand aus Anspannung, Unsicherheit und innerer Leere.</span></p>

            <h3>Was in deinem Alltag passiert:</h3>
            <p>Dein ganzes normales Leben bricht nach und nach weg. Du fängst an, deine Eltern und deine Familie anzulügen – wo du warst, mit wem du unterwegs bist, wofür du Geld brauchst. Zu Hause gibt es nur noch Streit oder du ziehst dich komplett in dein Zimmer zurück, weil du niemandem mehr in die Augen schauen kannst. In der Schule sacken deine Leistungen ab, weil du müde bist, unkonzentriert bist oder den Unterricht gar nicht mehr ernst nimmst. Alte, gute Hobbys oder echte Freunde lässt du fallen, weil die „nicht mehr zu deinem neuen Lifestyle passen“. Irgendwann steckst du so tief drin, dass du das Gefühl hast: <em>„Ich komme hier eh nicht mehr raus, jetzt ist auch alles egal.“</em></p>
        </section>

        <!-- 
