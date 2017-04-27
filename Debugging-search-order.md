### Demo1 

```
  let goal2 exp =
    conde
      [ call_fresh_named "t" (fun _t  ->
          MKStream.inc2 (fun () ->
          ?&  [ exp === !!0
              ; exp === !!1
              ])
        )
      ; call_fresh_named "es" (fun _t ->
            MKStream.inc2 (fun () -> exp === !!2 ))
      ; call_fresh_named "zz" (fun _t ->
            MKStream.inc2 (fun () -> exp === !!3 ))
      ]
  in
  run q goal2 (fun qs -> Stream.take ~n:2 qs
      |> List.map (fun rr -> rr#prj) |> List.iter (printfn "%d"));
```

```
(list-display
  (run 2 (exp)
    (conde
      ((fresh (t)
          (=== exp 0)
          (=== exp 1)
          ))
      ((fresh (es)
          (=== exp 2)))
      ((fresh (zzzzzzzzzs)
          (=== exp 3)))
          ))

)

; and expanded to 
(list-display (run 2 (exp)
  (lambdag@ (st)
    (lambda ()
     (let ((st (state-with-scope st (new-scope))))
      (mplus
        ; Bind was here
        (let ((scope (subst-scope (state-S st))))
          (let ( (t (var 't scope)) )
             (inc
               ((=== exp 1 ) st) )))

        (inc
          (begin (printf "herr\n")
          (mplus
            ; Bind was here
            (let ((scope (subst-scope (state-S st))))
              (let ( (es (var 'es scope)) )
                 (inc
                   ((=== exp 2) st) )))
          (inc
            ; Bind was here
            (let ((scope (subst-scope (state-S st))))
              (let ( (zzzzzzzzzzs (var 'zzzzzzzzzs scope)) )
                 (inc
                   ((=== exp 3) st) )))))))
  ))))
))
```