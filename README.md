import { cn } from "@/lib/utils";

interface ArcaneSigilProps {
  size?: "sm" | "md" | "lg" | "xl";
  animated?: boolean;
  className?: string;
  isActive?: boolean;
}

// Arcane symbols for the outer ring
const outerSymbols = [
  "△", "◇", "○", "☆", "◎", "⊕", "⊗", "⊙", "☽", "☾", "⬡", "✦"
];

// Runic-style text for the rings
const runeText = "◊⊕△⊗◇☆⊙○◎⬡☽☾✦⊕◊△⊗◇☆⊙○◎⬡☽☾";

export const ArcaneSigil = ({ 
  size = "lg", 
  animated = true, 
  className,
  isActive = false 
}: ArcaneSigilProps) => {
  const sizeClasses = {
    sm: "w-32 h-32",
    md: "w-48 h-48",
    lg: "w-80 h-80",
    xl: "w-[36rem] h-[36rem]",
  };

  // Generate dots for HUD-style dotted circles
  const generateDots = (radius: number, count: number) => {
    return Array.from({ length: count }, (_, i) => {
      const angle = (i * 360 / count - 90) * Math.PI / 180;
      return {
        x: 200 + radius * Math.cos(angle),
        y: 200 + radius * Math.sin(angle),
      };
    });
  };

  // Generate arc segments for HUD style
  const generateArcPath = (radius: number, startAngle: number, endAngle: number) => {
    const start = (startAngle - 90) * Math.PI / 180;
    const end = (endAngle - 90) * Math.PI / 180;
    const x1 = 200 + radius * Math.cos(start);
    const y1 = 200 + radius * Math.sin(start);
    const x2 = 200 + radius * Math.cos(end);
    const y2 = 200 + radius * Math.sin(end);
    const largeArc = endAngle - startAngle > 180 ? 1 : 0;
    return `M ${x1} ${y1} A ${radius} ${radius} 0 ${largeArc} 1 ${x2} ${y2}`;
  };

  return (
    <div className={cn("relative", sizeClasses[size], className)}>
      {/* Glow backdrop */}
      <div 
        className={cn(
          "absolute inset-0 rounded-full blur-3xl transition-opacity duration-500",
          isActive ? "opacity-50" : "opacity-25"
        )}
        style={{ background: "radial-gradient(circle, hsl(var(--primary)) 0%, transparent 60%)" }}
      />

      {/* HUD Outer frame - Tech segments */}
      <svg
        viewBox="0 0 400 400"
        className={cn(
          "absolute inset-0 w-full h-full",
          animated && "animate-rotate-slow"
        )}
        style={{ animationDuration: "120s" }}
      >
        <defs>
          <filter id="glow-hud">
            <feGaussianBlur stdDeviation="2" result="coloredBlur" />
            <feMerge>
              <feMergeNode in="coloredBlur" />
              <feMergeNode in="SourceGraphic" />
            </feMerge>
          </filter>
        </defs>
        
        {/* Outer HUD arc segments */}
        {[0, 30, 60, 120, 150, 180, 210, 270, 300, 330].map((angle, i) => (
          <path
            key={i}
            d={generateArcPath(195, angle, angle + 20)}
            fill="none"
            stroke="hsl(var(--primary))"
            strokeWidth="2"
            opacity={isActive ? "0.8" : "0.4"}
            filter="url(#glow-hud)"
          />
        ))}

        {/* Corner tech brackets */}
        {[45, 135, 225, 315].map((angle, i) => {
          const rad = (angle - 90) * Math.PI / 180;
          const x = 200 + 185 * Math.cos(rad);
          const y = 200 + 185 * Math.sin(rad);
          return (
            <g key={i} transform={`rotate(${angle}, ${x}, ${y})`}>
              <path
                d={`M ${x - 15} ${y - 8} L ${x - 15} ${y - 15} L ${x - 8} ${y - 15}`}
                fill="none"
                stroke="hsl(var(--primary))"
                strokeWidth="2"
                opacity="0.6"
              />
              <path
                d={`M ${x + 15} ${y + 8} L ${x + 15} ${y + 15} L ${x + 8} ${y + 15}`}
                fill="none"
                stroke="hsl(var(--primary))"
                strokeWidth="2"
                opacity="0.6"
              />
            </g>
          );
        })}
      </svg>

      {/* Outermost ring with symbols - Arcane layer */}
      <svg
        viewBox="0 0 400 400"
        className={cn(
          "absolute inset-0 w-full h-full",
          animated && "animate-rotate-slow"
        )}
        style={{ animationDuration: "80s" }}
      >
        <defs>
          <filter id="glow-outer">
            <feGaussianBlur stdDeviation="2" result="coloredBlur" />
            <feMerge>
              <feMergeNode in="coloredBlur" />
              <feMergeNode in="SourceGraphic" />
            </feMerge>
          </filter>
        </defs>
        
        {/* Main outer circle */}
        <circle
          cx="200"
          cy="200"
          r="175"
          fill="none"
          stroke="hsl(var(--primary))"
          strokeWidth="1"
          opacity="0.5"
          filter="url(#glow-outer)"
        />
        
        {/* Outer symbols in circles */}
        {outerSymbols.map((symbol, i) => {
          const angle = (i * 30) - 90;
          const rad = (angle * Math.PI) / 180;
          const x = 200 + 160 * Math.cos(rad);
          const y = 200 + 160 * Math.sin(rad);
          return (
            <g key={i}>
              <circle
                cx={x}
                cy={y}
                r="14"
                fill="none"
                stroke="hsl(var(--primary))"
                strokeWidth="1"
                opacity="0.5"
              />
              <text
                x={x}
                y={y + 4}
                textAnchor="middle"
                fontSize="12"
                fill="hsl(var(--primary))"
                opacity={isActive ? "1" : "0.7"}
                filter="url(#glow-outer)"
              >
                {symbol}
              </text>
            </g>
          );
        })}
      </svg>

      {/* HUD Dotted circle ring */}
      <svg
        viewBox="0 0 400 400"
        className={cn(
          "absolute inset-0 w-full h-full",
          animated && "animate-rotate-slow"
        )}
        style={{ animationDirection: "reverse", animationDuration: "60s" }}
      >
        {generateDots(140, 48).map((dot, i) => (
          <circle
            key={i}
            cx={dot.x}
            cy={dot.y}
            r={i % 4 === 0 ? "3" : "1.5"}
            fill="hsl(var(--primary))"
            opacity={i % 4 === 0 ? "0.8" : "0.4"}
          />
        ))}
      </svg>

      {/* Second ring - counter-rotating with runes */}
      <svg
        viewBox="0 0 400 400"
        className={cn(
          "absolute inset-0 w-full h-full",
          animated && "animate-rotate-slow"
        )}
        style={{ animationDirection: "reverse", animationDuration: "50s" }}
      >
        <circle
          cx="200"
          cy="200"
          r="130"
          fill="none"
          stroke="hsl(var(--primary))"
          strokeWidth="1"
          opacity="0.4"
        />
        <circle
          cx="200"
          cy="200"
          r="125"
          fill="none"
          stroke="hsl(var(--primary))"
          strokeWidth="0.5"
          opacity="0.3"
        />
        
        {/* Rune text around ring */}
        <defs>
          <path
            id="runeCircle"
            d="M 200,200 m -127,0 a 127,127 0 1,1 254,0 a 127,127 0 1,1 -254,0"
          />
        </defs>
        <text
          fill="hsl(var(--primary))"
          fontSize="9"
          opacity="0.5"
          letterSpacing="6"
        >
          <textPath href="#runeCircle">
            {runeText}
          </textPath>
        </text>
      </svg>

      {/* HUD Segmented tech ring */}
      <svg
        viewBox="0 0 400 400"
        className={cn(
          "absolute inset-0 w-full h-full",
          animated && "animate-rotate-slow"
        )}
        style={{ animationDuration: "40s" }}
      >
        {/* Segmented arcs */}
        {[0, 60, 120, 180, 240, 300].map((angle, i) => (
          <path
            key={i}
            d={generateArcPath(110, angle + 5, angle + 50)}
            fill="none"
            stroke="hsl(var(--primary))"
            strokeWidth={i % 2 === 0 ? "3" : "1.5"}
            opacity={isActive ? "0.7" : "0.4"}
            strokeLinecap="round"
          />
        ))}
        
        {/* Inner dashed circle */}
        <circle
          cx="200"
          cy="200"
          r="100"
          fill="none"
          stroke="hsl(var(--primary))"
          strokeWidth="0.5"
          strokeDasharray="8 4"
          opacity="0.3"
        />
      </svg>

      {/* Third ring - geometric patterns with tech style */}
      <svg
        viewBox="0 0 400 400"
        className={cn(
          "absolute inset-0 w-full h-full",
          animated && "animate-rotate-slow"
        )}
        style={{ animationDuration: "35s", animationDirection: "reverse" }}
      >
        <circle
          cx="200"
          cy="200"
          r="90"
          fill="none"
          stroke="hsl(var(--primary))"
          strokeWidth="1"
          opacity="0.5"
        />
        
        {/* Hexagonal markers around the ring */}
        {[0, 60, 120, 180, 240, 300].map((angle, i) => {
          const rad = ((angle - 90) * Math.PI) / 180;
          const x = 200 + 90 * Math.cos(rad);
          const y = 200 + 90 * Math.sin(rad);
          return (
            <g key={i}>
              {/* Hexagon shape */}
              <polygon
                points={`${x},${y-8} ${x+7},${y-4} ${x+7},${y+4} ${x},${y+8} ${x-7},${y+4} ${x-7},${y-4}`}
                fill="hsl(var(--primary))"
                opacity={isActive ? "0.6" : "0.3"}
              />
              <polygon
                points={`${x},${y-8} ${x+7},${y-4} ${x+7},${y+4} ${x},${y+8} ${x-7},${y+4} ${x-7},${y-4}`}
                fill="none"
                stroke="hsl(var(--primary))"
                strokeWidth="1"
                opacity="0.7"
              />
            </g>
          );
        })}
      </svg>

      {/* Inner ring with triangles - mixed arcane/tech */}
      <svg
        viewBox="0 0 400 400"
        className={cn(
          "absolute inset-0 w-full h-full",
          animated && "animate-rotate-slow"
        )}
        style={{ animationDirection: "reverse", animationDuration: "25s" }}
      >
        <circle
          cx="200"
          cy="200"
          r="75"
          fill="none"
          stroke="hsl(var(--primary))"
          strokeWidth="1"
          opacity="0.4"
        />
        
        {/* Triangles pointing outward */}
        {[0, 72, 144, 216, 288].map((angle, i) => {
          const rad = ((angle - 90) * Math.PI) / 180;
          const x = 200 + 75 * Math.cos(rad);
          const y = 200 + 75 * Math.sin(rad);
          return (
            <polygon
              key={i}
              points={`${x},${y - 10} ${x - 6},${y + 5} ${x + 6},${y + 5}`}
              fill={isActive ? "hsl(var(--primary))" : "none"}
              fillOpacity="0.4"
              stroke="hsl(var(--primary))"
              strokeWidth="1"
              opacity="0.7"
              transform={`rotate(${angle}, ${x}, ${y})`}
            />
          );
        })}
      </svg>

      {/* HUD Data rings - small status indicators */}
      <svg
        viewBox="0 0 400 400"
        className="absolute inset-0 w-full h-full"
      >
        {/* Small tick marks */}
        {Array.from({ length: 36 }, (_, i) => {
          const angle = (i * 10 - 90) * Math.PI / 180;
          const r1 = 68;
          const r2 = i % 3 === 0 ? 62 : 65;
          return (
            <line
              key={i}
              x1={200 + r1 * Math.cos(angle)}
              y1={200 + r1 * Math.sin(angle)}
              x2={200 + r2 * Math.cos(angle)}
              y2={200 + r2 * Math.sin(angle)}
              stroke="hsl(var(--primary))"
              strokeWidth={i % 3 === 0 ? "1.5" : "0.5"}
              opacity={i % 3 === 0 ? "0.6" : "0.3"}
            />
          );
        })}
      </svg>

      {/* Central hexagram / star pattern */}
      <svg
        viewBox="0 0 400 400"
        className="absolute inset-0 w-full h-full"
      >
        <defs>
          <filter id="glow-center">
            <feGaussianBlur stdDeviation="4" result="coloredBlur" />
            <feMerge>
              <feMergeNode in="coloredBlur" />
              <feMergeNode in="SourceGraphic" />
            </feMerge>
          </filter>
          <radialGradient id="centerGradient" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stopColor="hsl(var(--primary))" stopOpacity={isActive ? "0.3" : "0.1"} />
            <stop offset="100%" stopColor="hsl(var(--primary))" stopOpacity="0" />
          </radialGradient>
        </defs>

        {/* Center glow fill */}
        <circle
          cx="200"
          cy="200"
          r="55"
          fill="url(#centerGradient)"
        />

        {/* Inner circle */}
        <circle
          cx="200"
          cy="200"
          r="55"
          fill="none"
          stroke="hsl(var(--primary))"
          strokeWidth="1.5"
          opacity={isActive ? "0.8" : "0.5"}
          filter="url(#glow-center)"
        />
        
        {/* Eight-pointed star */}
        <polygon
          points="200,150 208,180 240,165 212,195 245,220 208,210 200,245 192,210 155,220 188,195 160,165 192,180"
          fill="none"
          stroke="hsl(var(--primary))"
          strokeWidth="1.5"
          opacity={isActive ? "0.9" : "0.6"}
          filter="url(#glow-center)"
          className={cn(animated && "animate-pulse-glow")}
        />
        
        {/* Central diamond */}
        <polygon
          points="200,175 220,200 200,225 180,200"
          fill="none"
          stroke="hsl(var(--primary))"
          strokeWidth="1.5"
          opacity="0.8"
          filter="url(#glow-center)"
        />
        
        {/* Cross lines */}
        {[0, 45, 90, 135].map((angle, i) => {
          const rad1 = ((angle - 90) * Math.PI) / 180;
          const rad2 = ((angle + 180 - 90) * Math.PI) / 180;
          return (
            <line
              key={i}
              x1={200 + 50 * Math.cos(rad1)}
              y1={200 + 50 * Math.sin(rad1)}
              x2={200 + 50 * Math.cos(rad2)}
              y2={200 + 50 * Math.sin(rad2)}
              stroke="hsl(var(--primary))"
              strokeWidth="0.5"
              opacity="0.4"
            />
          );
        })}
        
        {/* Center point */}
        <circle
          cx="200"
          cy="200"
          r="6"
          fill="hsl(var(--primary))"
          opacity={isActive ? "1" : "0.7"}
          filter="url(#glow-center)"
          className={cn(animated && "animate-pulse-glow")}
        />
        
        {/* Inner ring of small dots */}
        {generateDots(35, 12).map((dot, i) => (
          <circle
            key={i}
            cx={dot.x}
            cy={dot.y}
            r="2"
            fill="hsl(var(--primary))"
            opacity="0.5"
          />
        ))}
      </svg>

      {/* Innermost decorative ring - tech style */}
      <svg
        viewBox="0 0 400 400"
        className={cn(
          "absolute inset-0 w-full h-full",
          animated && "animate-rotate-slow"
        )}
        style={{ animationDuration: "15s" }}
      >
        <circle
          cx="200"
          cy="200"
          r="45"
          fill="none"
          stroke="hsl(var(--primary))"
          strokeWidth="0.5"
          strokeDasharray="2 6"
          opacity="0.4"
        />
        
        {/* Tiny status dots */}
        {[0, 90, 180, 270].map((angle, i) => {
          const rad = (angle - 90) * Math.PI / 180;
          return (
            <circle
              key={i}
              cx={200 + 45 * Math.cos(rad)}
              cy={200 + 45 * Math.sin(rad)}
              r="3"
              fill="hsl(var(--primary))"
              opacity={isActive ? "0.9" : "0.5"}
              className={cn(animated && "animate-pulse-glow")}
            />
          );
        })}
      </svg>
    </div>
  );
};
  
