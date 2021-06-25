### XP Practices:
- CI
- Code Quality
- Test-First
- (Refactoring)

- Pair Programming (as main practice)


### Testing:
- einen static Data Mock Core ohne Events für UI Testing (billig)
- evtl. einen FFI Mock für Events für Telegram-Core tests (price to be determined)
- Test-DataCenter von Telegram (Test Resources to need less random draws with TDLib connections) für API Assumptions

-> TelegramCore Tests (incl. Test-DC tests) + TelegramUI Tests


### Retro zu Sprint 2:
- Merge Request-Prozess funktioniert gut
- zum mergen von Dev in den eigenen Branch auch git außerhalb von Squeak
- Test-First war schon ganz cool

- wir brauchen eigene extensions zum MTF
- Neverending Spaß mit TdLib und Probleme beim Testing
- Schedule sync zum pair Programming manchmal schwer

- etwas bei user count und popup Aufwand unterschätzt, user store war etwas einfacher


### Emojis:
- font tabellen wieder entzerren (werden beim Import gesquashed)
- TextMorphs mit Platzhaltern und ImageMorphs


### Dynamisches Nachladen von Daten
- Datenklassen kennen core noch nicht, müssen aber Daten nachladen (Chat Members nachladen, Senders nachladen in Chat history)
- Core muss dafür an Datenobjekte weitergegeben werden
- Datenobjekte führen Requests direkt auf der Core aus
- Alle kennen Core 👎 
- Core kennt wenig, fragt nur an 👍 
- Datenobjekte entsprechen OOP 👍 

Andere Option 1:
- Core fragt für alle Datenobjekte selbst an
- Core weiß zu viel 👎 
- Datenobjekte müssen Core nicht kennen 👍 

Andere Option 2:
- Core gibt Event an `*Handler` weiter
- Handler fragt Daten an
- Core weiß von nichts 👍 
- Datenobjekte wissen von nichts 👍 
- UI müsste selbst Logik implementieren um Daten nachzuladen 👎 



***
### F# experimental pair programming:
Task was to implement the following:
- Merge Sort:
  - divide
  - conquer (recursively call again)
  - merge
- input (read from console)

Team 1 (2p) after 59: (100%)
- finished

Team 2 (2p) after 59:
- Merge:
  - divide
  - conquer (recursively call again)
  - merge

Team 3 (1p): ()
- Merge:
  - divide

Team 4 (1p):
- Merge buggy:
  - divide
  - conquer (recursively call again)
  - merge

### Team 2 code
    let rec merge (values: int list) (left: int list) (right: int list) = 
    if left.Length = 0 then values @ right
    elif right.Length = 0 then values @ left
    elif right.[0] <= left.[0] then 
        merge (values @ [right.[0]]) (left) (right.Tail)
    else
        merge (values @ [left.[0]]) (left.Tail) (right)
    
    let rec merge_sort (values : int list) =
    if values.Length < 2 then values
    else
        let empty = []
        let left = merge_sort values.[..(values.Length / 2 - 1)]
        let right = merge_sort values.[(values.Length / 2)..]
        merge empty left right

    let reverseList list = List.fold (fun acc elem -> elem::acc) [] list

    let values = reverseList [ 1..10 ]

    for i in (merge_sort values) do
    printfn "%d" i



### Team 1 code
    let numberList = [| 4; 3; 2; 1 |]
    let numberList2 = [| 19; 2111; 32; 94; 45 |]

    let rec merge (a: array<int>) (b: array<int>) =
            if a.Length = 0 then b
            elif b.Length = 0 then a
            elif a.[0] < b.[0] then (Array.append [| a.[0] |] (merge (a.[1..]) b))
            else (Array.append [| b.[0] |] (merge a (b.[1..])))

    let rec mergeSort (a: array<int>) =
            if a.Length < 2 then a
            else (merge (mergeSort a.[.. ((a.Length/2)-1)]) (mergeSort a.[(a.Length/2) ..]))

    let rec readInput n =
        if n = 0 then [||]
        else
        let inpString = System.Console.ReadLine()
        let integer = System.Convert.ToInt32(inpString)
        Array.append [| integer |] (readInput (n-1))


    [<EntryPoint>]
    let main argv =
        let nString = System.Console.ReadLine()
        let n = System.Convert.ToInt32(nString)

        let numbers = readInput n

        for num in mergeSort(numbers) do 
                System.Console.Write(num)
                System.Console.Write(" ")
        System.Console.WriteLine("")
        0 // Return an integer exit code
