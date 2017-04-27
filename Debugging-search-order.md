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

### Demo2 

```
  let goal1 exp =
    conde [ call_fresh_named "t1" (fun t1 ->
              MKStream.inc2 @@ fun () ->
              ?&  [ (exp === !!0)
                  (* ; conde [ (t1 === !!1) (*&&& (t1 === !!2) *) ] *)
                  ]
              )
          ; call_fresh_named "t2" (fun t2 ->
              MKStream.inc2 @@ fun () ->
              ?&  [ (exp === !!3)
                  (* ; conde [ (t2 === !!4) (*&&& (t2 === !!5) *) ] *)
                  ]
              )
          ; call_fresh_named "t3" (fun t3 ->
              MKStream.inc2 @@ fun () ->
              ?&  [ (exp === !!6)
                  (* ; conde [ (t3 === !!7) (*&&& (t3 === !!8) *) ] *)
                  ]
              )
          ]
  in

  run q goal1 (fun qs -> Stream.take ~n:(-1) qs
    |> List.map (fun rr -> rr#prj) |> List.iter (printfn "%d") );
```

```
  (run* (exp)
    (conde
      ((fresh (t1)
          (=== exp 0)
          ;(conde
          ;  ((=== t1 1) );(=== t1 2))
          ;)
          ))
      ((fresh (t2)
          (=== exp 3)
          ;(conde
          ;  ((=== t2 4) );(=== t2 5))
          ;)
          ))
      ((fresh (t3)
          (=== exp 6)
          ;(conde
          ;  ((=== t3 7) );(=== t3 8))
          ;)
          ))
    )
  )
```