(require bootstrap2012/bootstrap-teachpack)

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;; 0. Game title: Write the title of your game here
(define TITLE "My Game")
(define TITLE-COLOR "white")

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;; Graphics - danger, target, projectile and player images
(define BACKGROUND (bitmap/url "http://www.bootstrapworld.org/clipart/Backgrounds/Night%20Forest.jpg"))
(define DANGER (bitmap/url "http://www.clker.com/cliparts/f/7/9/a/11949848182045168189eagle_01.svg.hi.png"))
(define TARGET (circle 20 "solid" "green"))
(define PLAYER (bitmap/url "http://www.bootstrapworld.org/clipart/Monsters/Robot.png"))


;; here's a screenshot of the game, with the PLAYER at (320, 240),
;; the TARGET at (400 500) and the DANGER at (150, 200)
(define SCREENSHOT (put-image DANGER
                                150 200
                                (put-image TARGET
                                           500 400
                                           (put-image PLAYER
                                                      320 240
                                                      BACKGROUND))))

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;; 1. Making the Danger and the Target Move

; update-danger: Number -> Number
; given the danger's x-coordinate, output the NEXT x

;; write EXAMPLEs for update-danger below this line


(define (update-danger x)
  (- x 50))

