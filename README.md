# StudentSuccessDebugger2
import { useState, useEffect, useRef } from "react";
import { useLocation } from "wouter";
import { motion, AnimatePresence } from "framer-motion";
import { TerminalButton } from "@/components/TerminalButton";
import { StatusPanel } from "@/components/StatusPanel";
import { GlitchText } from "@/components/GlitchText";
import { useSubmitScore } from "@/hooks/use-scores";
import { useToast } from "@/hooks/use-toast";
import canvasConfetti from "canvas-confetti";
import { ShieldAlert, Cpu, Hash, Terminal } from "lucide-react";
import { cn } from "@/lib/utils";

type Operation = "+" | "-" | "*" | "/";

interface Problem {
  id: string;
  text: string;
  answer: number;
  displayAnswer?: string;
  lastOp?: Operation;
}

export default function Game() {
  const [location, setLocation] = useLocation();
  const { toast } = useToast();
  const submitScore = useSubmitScore();

  // Extract username from query param (simulated session)
  const username = new URLSearchParams(window.location.search).get("user");

  // Game State
  const [isPlaying, setIsPlaying] = useState(false);
  const [score, setScore] = useState(0);
  const [bugsFixed, setBugsFixed] = useState(0);
  const [integrity, setIntegrity] = useState(100);
  const [currentProblem, setCurrentProblem] = useState<Problem | null>(null);
  const [input, setInput] = useState("");
  const [isWrong, setIsWrong] = useState(false);
  
  // Attempt tracking
  const [attemptsRemaining, setAttemptsRemaining] = useState(3);
  const [correctAttempts, setCorrectAttempts] = useState(0);
  const [wrongAttempts, setWrongAttempts] = useState(0);
  const [gameOverReason, setGameOverReason] = useState("");
  const [lastOp, setLastOp] = useState<Operation | null>(null);
  const [maxProblems, setMaxProblems] = useState(0);
  const [problemsCompleted, setProblemsCompleted] = useState(0);
  
  // Timer
  const [timeRemaining, setTimeRemaining] = useState(30);
  
  const inputRef = useRef<HTMLInputElement>(null);
  const timerRef = useRef<NodeJS.Timeout | null>(null);

  // Redirect if no user
  useEffect(() => {
    if (!username) setLocation("/");
  }, [username, setLocation]);

  // Focus input on game start
  useEffect(() => {
    if (isPlaying && inputRef.current) {
      inputRef.current.focus();
    }
  }, [isPlaying, currentProblem]);

  // Timer countdown
  useEffect(() => {
    if (!isPlaying || !currentProblem) return;

    setTimeRemaining(30);
    
    timerRef.current = setInterval(() => {
      setTimeRemaining(prev => {
        if (prev <= 1) {
          // Time's up - counts as a wrong attempt
          setIsWrong(true);
          const newWrong = wrongAttempts + 1;
          setWrongAttempts(newWrong);
          const newScore = Math.max(0, score - 5);
          setScore(newScore);
          
          if (newWrong >= 3) {
            // 3 wrong attempts - GAME OVER
            toast({
              title: "TIME EXPIRED - SYSTEM FAILURE",
              description: `3 incorrect attempts. Game Over. Score reset to 0.`,
              variant: "destructive"
            });
            setScore(0);
            setGameOverReason(`FAILED: Time expired on 3 attempts`);
            setTimeout(() => setIsPlaying(false), 1500);
          } else {
            const attemptsLeft = 3 - newWrong;
            toast({
              title: "TIME EXPIRED",
              description: `-5 Points | ${attemptsLeft} attempt${attemptsLeft !== 1 ? 's' : ''} remaining`,
              variant: "destructive"
            });
          }
          
          if (timerRef.current) clearInterval(timerRef.current);
          return 0;
        }
        return prev - 1;
      });
    }, 1000);

    return () => {
      if (timerRef.current) clearInterval(timerRef.current);
    };
  }, [isPlaying, currentProblem, wrongAttempts, score]);

  // Generate math problem with order of operations
  const generateProblem = () => {
    const ops: Operation[] = ["+", "-", "*"];
    // Increase difficulty faster: every 50 points adds more complexity
    const difficultyMultiplier = Math.floor(score / 50) + 1;
    const maxMultiplier = Math.min(difficultyMultiplier, 10); // Cap at 10x
    
    // Generate 3-number problem to show order of operations
    const a = Math.floor(Math.random() * 15 * maxMultiplier) + 1;
    const b = Math.floor(Math.random() * 15 * maxMultiplier) + 1;
    const c = Math.floor(Math.random() * 15 * maxMultiplier) + 1;
    
    // Randomly choose which operations to use - avoid same operation twice in a row
    let op1 = ops[Math.floor(Math.random() * ops.length)];
    let op2 = ops[Math.floor(Math.random() * ops.length)];
