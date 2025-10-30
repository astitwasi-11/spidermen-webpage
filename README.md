import React, { useState, useEffect } from 'react';
import {
  motion,
  AnimatePresence,
  useScroll,
  useTransform,
  useAnimation,
} from 'framer-motion';
import {
  XCircle,
  ArrowRight,
  User,
  Mail,
  MessageSquare,
  ArrowDown,
  Globe,
} from 'lucide-react';

// --- Data for Our Spider-Heroes ---
// We define all character data here for easy management.
const spiderHeroes = [
  {
    id: 'miles',
    name: 'Miles Morales',
    universe: 'Earth-1610',
    img: 'https://placehold.co/600x800/1A1A1A/FF0000?text=Miles',
    colors: ['#FF0000', '#1A1A1A'], // [Primary Neon, Background]
    story:
      "After being bitten by a genetically-engineered spider, Brooklyn teen Miles Morales gains spider-like abilities. He's thrust into the role of Spider-Man, learning from other-dimensional heroes to save the multiverse.",
    powers: [
      'Standard Spider-Abilities',
      'Venom Strike (Bio-Electricity)',
      'Invisibility',
      'Spider-Sense',
    ],
  },
  {
    id: 'gwen',
    name: 'Gwen Stacy',
    universe: 'Earth-65',
    img: 'https://placehold.co/600x800/FFFFFF/00FFFF?text=Gwen',
    colors: ['#00FFFF', '#FFFFFF'],
    story:
      'In her universe, Gwen Stacy was bitten by the radioactive spider, becoming Spider-Woman (or Spider-Gwen). A skilled drummer and graceful fighter, she balances her hero life with her band, The Mary Janes.',
    powers: [
      'Standard Spider-Abilities',
      'Keen Detective Skills',
      'Expert Hand-to-Hand Combat',
      'Dimension-Hopping Watch',
    ],
  },
  {
    id: 'peter',
    name: 'Peter B. Parker',
    universe: 'Earth-616 (ish)',
    img: 'https://placehold.co/600x800/FF0000/0000FF?text=Peter+B.',
    colors: ['#0000FF', '#FF0000'],
    story:
      "This is an older, more jaded Peter Parker who has been Spider-Man for over 20 years. He's divorced, out of shape, but still has the heart of a hero. He becomes a reluctant mentor to Miles.",
    powers: [
      'Standard Spider-Abilities',
      'Genius-Level Intellect',
      'Experienced Crimefighter',
      'Witty Banter (Sometimes)',
    ],
  },
  {
    id: '2099',
    name: 'Miguel O\'Hara',
    universe: 'Earth-928',
    img: 'https://placehold.co/600x800/0000FF/FF0000?text=2099',
    colors: ['#FF0000', '#0000FF'],
    story:
      'Miguel O\'Hara is the Spider-Man of 2099, from a futuristic Nueva York. A brilliant geneticist, he accidentally rewrote his DNA with spider genes. He is the stern leader of the Spider-Society.',
    powers: [
      'Superhuman Strength & Agility',
      'Talons & Fangs',
      'Accelerated Vision',
      'Genius-Level Intellect',
    ],
  },
  {
    id: 'noir',
    name: 'Spider-Man Noir',
    universe: 'Earth-90214',
    img: 'https://placehold.co/600x800/333333/FFFFFF?text=Noir',
    colors: ['#FFFFFF', '#333333'],
    story:
      'From a 1930s, black-and-white universe, this Peter Parker is a hard-boiled detective who fights crime with a revolver and a grim demeanor. He was granted spider-powers by a mystical "Spider-God".',
    powers: [
      'Standard Spider-Abilities',
      'Expert Marksman',
      'Master Detective',
      'Stealth',
    ],
  },
  {
    id: 'ham',
    name: 'Peter Porker',
    universe: 'Earth-8311',
    img: 'https://placehold.co/600x800/FFC0CB/FF0000?text=Spider-Ham',
    colors: ['#FF0000', '#FFC0CB'],
    story:
      "Peter Porker was a spider bitten by a radioactive pig (May Porker). Now, he's the Spectacular Spider-Ham! A cartoon character with cartoon physics, he brings levity and anvils to any fight.",
    powers: [
      'Standard Spider-Abilities',
      'Cartoon Physics',
      'Mallet Space',
      'Comedic Timing',
    ],
  },
];

// --- Reusable Motion Variants ---
// These are templates for animations we can reuse.
const fadeIn = {
  hidden: { opacity: 0, y: 20 },
  visible: {
    opacity: 1,
    y: 0,
    transition: {
      duration: 0.6,
      ease: 'easeOut',
    },
  },
};

const staggerContainer = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1,
    },
  },
};

// --- Main App Component ---
// This is the root of our application.
export default function App() {
  // State to track which hero modal is open
  const [selectedHero, setSelectedHero] = useState(null);

  return (
    <div className="bg-gray-950 text-white font-sans overflow-x-hidden relative">
      {/* The animated background is fixed and stays behind all content */}
      <AnimatedBackground />

      {/* All content sections are stacked vertically. 
        `relative z-10` ensures they appear on top of the background.
      */}
      <main className="relative z-10">
        <HeroSection />
        <SpiderHeroes
          setSelectedHero={setSelectedHero}
        />
        <MultiverseMap />
        <JoinMultiverse />
      </main>

      {/* AnimatePresence handles the "enter" and "exit" animations
        of the modal when `selectedHero` changes.
      */}
      <AnimatePresence>
        {selectedHero && (
          <HeroModal
            hero={selectedHero}
            onClose={() => setSelectedHero(null)}
          />
        )}
      </AnimatePresence>
    </div>
  );
}

// --- 1. Animated Background Component ---
// Creates the futuristic, particle-filled multiverse vibe.
function AnimatedBackground() {
  const orbs = [
    {
      size: 'w-[500px] h-[500px]',
      position: 'top-[-10%] left-[-20%]',
      color: 'bg-red-500',
      animate: {
        x: [0, 100, -50, 0],
        y: [0, -50, 100, 0],
      },
      transition: {
        duration: 30,
        repeat: Infinity,
        ease: 'linear',
      },
    },
    {
      size: 'w-[400px] h-[400px]',
      position: 'top-[30%] right-[-15%]',
      color: 'bg-blue-500',
      animate: {
        x: [0, -80, 40, 0],
        y: [0, 60, -30, 0],
      },
      transition: {
        duration: 25,
        repeat: Infinity,
        ease: 'linear',
      },
    },
    {
      size: 'w-[300px] h-[300px]',
      position: 'bottom-[-10%] left-[20%]',
      color: 'bg-purple-500',
      animate: {
        x: [0, 50, -100, 0],
        y: [0, -30, 60, 0],
      },
      transition: {
        duration: 20,
        repeat: Infinity,
        ease: 'linear',
      },
    },
  ];

  return (
    <div className="fixed top-0 left-0 w-full h-full -z-10 overflow-hidden">
      {/* This is the base "web" pattern */}
      <div
        className="absolute inset-0 opacity-[0.03]"
        style={{
          backgroundImage:
            'linear-gradient(to right, #FFF 1px, transparent 1px), linear-gradient(to bottom, #FFF 1px, transparent 1px)',
          backgroundSize: '40px 40px',
        }}
      ></div>

      {/* These are the glowing "portals" or energy orbs */}
      {orbs.map((orb, i) => (
        <motion.div
          key={i}
          className={`absolute ${orb.size} ${orb.position} ${orb.color} rounded-full opacity-20 blur-3xl`}
          animate={orb.animate}
          transition={orb.transition}
        />
      ))}
    </div>
  );
}

// --- 2. Hero Section Component ---
// The cinematic intro text animation.
function HeroSection() {
  const introText = 'One multiverse.';
  const subText = 'Infinite Spider-Men.';

  // Variants for the glitch/light-ray effect
  const glitch = {
    hidden: { opacity: 0, y: 10, filter: 'blur(5px)' },
    visible: (i) => ({
      opacity: 1,
      y: 0,
      filter: 'blur(0px)',
      transition: {
        delay: i * 0.05 + 0.5,
        duration: 0.5,
      },
    }),
  };

  const glow = {
    textShadow: [
      '0 0 5px #fff, 0 0 10px #fff, 0 0 15px #FF00FF, 0 0 20px #FF00FF',
      '0 0 5px #fff, 0 0 10px #fff, 0 0 15px #00FFFF, 0 0 20px #00FFFF',
      '0 0 5px #fff, 0 0 10px #fff, 0 0 15px #FF0000, 0 0 20px #FF0000',
      '0 0 5px #fff, 0 0 10px #fff, 0 0 15px #FF00FF, 0 0 20px #FF00FF',
    ],
    transition: {
      duration: 3,
      repeat: Infinity,
      ease: 'easeInOut',
    },
  };

  return (
    <section className="h-screen flex flex-col items-center justify-center text-center p-4 relative">
      <motion.h1
        className="text-5xl md:text-7xl lg:text-8xl font-black uppercase tracking-tighter"
        variants={staggerContainer}
        initial="hidden"
        animate="visible"
      >
        {/* Split text into letters for staggered animation */}
        {introText.split('').map((char, i) => (
          <motion.span
            key={i}
            custom={i}
            variants={glitch}
            className="inline-block"
            style={{ textShadow: '0 0 8px rgba(255, 0, 0, 0.7)' }}
          >
            {char === ' ' ? '\u00A0' : char}
          </motion.span>
        ))}
      </motion.h1>

      <motion.h2
        className="text-4xl md:text-6xl lg:text-7xl font-black uppercase text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 via-pink-500 to-red-500"
        variants={staggerContainer}
        initial="hidden"
        animate="visible"
      >
        {subText.split('').map((char, i) => (
          <motion.span
            key={i}
            custom={i}
            variants={glitch}
            className="inline-block"
            style={{ transitionDelay: `${i * 0.05 + 1}s` }}
          >
            {char === ' ' ? '\u00A0' : char}
          </motion.span>
        ))}
      </motion.h2>

      <motion.div
        className="absolute bottom-10"
        animate={{ y: [0, 10, 0] }}
        transition={{ duration: 1.5, repeat: Infinity, ease: 'easeInOut' }}
      >
        <ArrowDown size={32} className="text-gray-400" />
      </motion.div>
    </section>
  );
}

// --- 3. Spider-Heroes Section ---
// This section holds the grid of character cards.
function SpiderHeroes({ setSelectedHero }) {
  return (
    <section className="py-20 px-4">
      <motion.h2
        className="text-4xl md:text-5xl font-black text-center mb-12 uppercase"
        variants={fadeIn}
        initial="hidden"
        whileInView="visible"
        viewport={{ once: true, amount: 0.5 }}
      >
        Meet the Spider-Heroes
      </motion.h2>

      <motion.div
        className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 max-w-7xl mx-auto"
        variants={staggerContainer}
        initial="hidden"
        whileInView="visible"
        viewport={{ once: true, amount: 0.2 }}
      >
        {spiderHeroes.map((hero) => (
          <CharacterCard
            key={hero.id}
            hero={hero}
            onCardClick={setSelectedHero}
          />
        ))}
      </motion.div>
    </section>
  );
}

// --- 4. Character Card Component ---
// A single hero card, which animates on hover and click.
function CharacterCard({ hero, onCardClick }) {
  const neonColor = hero.colors[0] || '#FFFFFF';

  return (
    <motion.div
      // This `layoutId` is the key. It links this card
      // to the modal for a seamless transition.
      layoutId={`hero-card-${hero.id}`}
      onClick={() => onCardClick(hero)}
      className="rounded-2xl bg-gray-900 overflow-hidden cursor-pointer shadow-lg"
      variants={fadeIn}
      whileHover={{
        scale: 1.05,
        boxShadow: `0 0 25px ${neonColor}, 0 0 10px ${neonColor}`,
      }}
      transition={{ duration: 0.3 }}
    >
      <motion.img
        // We also give the image a layoutId to help Framer Motion
        layoutId={`hero-image-${hero.id}`}
        src={hero.img}
        alt={hero.name}
        className="w-full h-96 object-cover object-top"
      />
      <div className="p-6">
        <motion.h3
          layoutId={`hero-name-${hero.id}`}
          className="text-2xl font-bold"
          style={{ color: neonColor }}
        >
          {hero.name}
        </motion.h3>
        <motion.p
          layoutId={`hero-universe-${hero.id}`}
          className="text-sm text-gray-400"
        >
          {hero.universe}
        </motion.p>
      </div>
    </motion.div>
  );
}

// --- 5. Hero Modal Component ---
// The expanded view when a character card is clicked.
function HeroModal({ hero, onClose }) {
  const neonColor = hero.colors[0] || '#FFFFFF';

  return (
    <motion.div
      // This is the full-screen overlay
      className="fixed inset-0 z-50 flex items-center justify-center p-4"
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      transition={{ duration: 0.3 }}
    >
      {/* Background overlay that closes modal on click */}
      <motion.div
        className="absolute inset-0 bg-black/80 backdrop-blur-md"
        onClick={onClose}
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        exit={{ opacity: 0 }}
      ></motion.div>

      {/* This is the content card that animates from the CharacterCard */}
      <motion.div
        layoutId={`hero-card-${hero.id}`}
        className="relative z-10 w-full max-w-4xl max-h-[90vh] bg-gray-900 rounded-2xl overflow-hidden shadow-2xl"
        style={{ boxShadow: `0 0 40px ${neonColor}, 0 0 15px ${neonColor}` }}
      >
        <motion.button
          onClick={onClose}
          className="absolute top-4 right-4 text-white z-20"
          whileHover={{ scale: 1.2, color: neonColor }}
        >
          <XCircle size={32} />
        </motion.button>

        <div className="flex flex-col md:flex-row max-h-[90vh]">
          <motion.img
            layoutId={`hero-image-${hero.id}`}
            src={hero.img}
            alt={hero.name}
            className="w-full md:w-1/2 h-64 md:h-auto object-cover object-top"
          />
          <motion.div
            className="w-full md:w-1/2 p-8 overflow-y-auto"
            initial="hidden"
            animate="visible"
            variants={staggerContainer}
          >
            <motion.h3
              layoutId={`hero-name-${hero.id}`}
              className="text-4xl font-black"
              style={{ color: neonColor }}
              variants={fadeIn}
            >
              {hero.name}
            </motion.HS>
            <motion.p
              layoutId={`hero-universe-${hero.id}`}
              className="text-lg text-gray-400 mb-4"
              variants={fadeIn}
            >
              {hero.universe}
            </motion.p>

            <motion.div variants={fadeIn}>
              <h4
                className="text-xl font-bold mb-2"
                style={{ color: neonColor }}
              >
                Story
              </h4>
              <p className="text-gray-300 mb-6">{hero.story}</p>
            </motion.div>

            <motion.div variants={fadeIn}>
              <h4
                className="text-xl font-bold mb-2"
                style={{ color: neonColor }}
              >
                Powers
              </h4>
              <ul className="list-disc list-inside text-gray-300 space-y-1">
                {hero.powers.map((power, i) => (
                  <li key={i}>{power}</li>
                ))}
              </ul>
            </motion.div>
          </motion.div>
        </div>
      </motion.div>
    </motion.div>
  );
}

// --- 6. Multiverse Map Section ---
// A stylized, animated SVG map showing universe connections.
function MultiverseMap() {
  // We use useScroll to track scroll progress within this section
  const { scrollYProgress } = useScroll();
  
  // Animate path drawing based on scroll
  const pathLength = useTransform(scrollYProgress, [0, 1], [0, 1]);

  // Points for our map (simplified)
  const universes = [
    { id: '1610', name: 'Miles (1610)', cx: 150, cy: 250, color: '#FF0000' },
    { id: '65', name: 'Gwen (65)', cx: 350, cy: 100, color: '#00FFFF' },
    { id: '616', name: 'Peter B. (616)', cx: 400, cy: 400, color: '#0000FF' },
    { id: '928', name: 'Miguel (928)', cx: 650, cy: 150, color: '#FF0000' },
    { id: '90214', name: 'Noir (90214)', cx: 850, cy: 300, color: '#FFFFFF' },
    { id: '8311', name: 'Ham (8311)', cx: 600, cy: 450, color: '#FFC0CB' },
  ];

  // Connections between universes
  const connections = [
    { from: '1610', to: '65' },
    { from: '1610', to: '616' },
    { from: '65', to: '928' },
    { from: '616', to: '8311' },
    { from: '928', to: '90214' },
    { from: '616', to: '928' },
  ];

  return (
    <section className="py-20 px-4">
      <motion.h2
        className="text-4xl md:text-5xl font-black text-center mb-12 uppercase"
        variants={fadeIn}
        initial="hidden"
        whileInView="visible"
        viewport={{ once: true, amount: 0.5 }}
      >
        The Multiverse Web
      </motion.h2>
      <motion.div
        className="w-full max-w-5xl mx-auto"
        variants={fadeIn}
        initial="hidden"
        whileInView="visible"
        viewport={{ once: true, amount: 0.2 }}
      >
        <svg
          viewBox="0 0 1000 500"
          className="w-full h-auto"
        >
          {/* Draw connecting web lines */}
          {connections.map((link, i) => {
            const fromNode = universes.find((u) => u.id === link.from);
            const toNode = universes.find((u) => u.id === link.to);
            if (!fromNode || !toNode) return null;

            return (
              <motion.path
                key={i}
                d={`M ${fromNode.cx} ${fromNode.cy} Q ${(fromNode.cx + toNode.cx) / 2} ${(fromNode.cy + toNode.cy) / 2} ${toNode.cx} ${toNode.cy}`}
                stroke="#FFF"
                strokeOpacity="0.3"
                strokeWidth="2"
                fill="none"
                // Animate the path drawing in
                initial={{ pathLength: 0 }}
                whileInView={{ pathLength: 1 }}
                transition={{ duration: 1, delay: i * 0.2 }}
                viewport={{ once: true }}
              />
            );
          })}

          {/* Draw universe nodes */}
          {universes.map((uni) => (
            <g key={uni.id}>
              {/* Pulsing glow effect */}
              <motion.circle
                cx={uni.cx}
                cy={uni.cy}
                r="15"
                fill={uni.color}
                opacity="0.5"
                animate={{
                  scale: [1, 1.5, 1],
                  opacity: [0.3, 0.7, 0.3],
                }}
                transition={{
                  duration: 2,
                  repeat: Infinity,
                  delay: Math.random(),
                }}
              />
              {/* Solid core */}
              <circle cx={uni.cx} cy={uni.cy} r="8" fill={uni.color} />
              <text
                x={uni.cx}
                y={uni.cy + 30}
                fill="#FFF"
                textAnchor="middle"
                fontSize="14"
                className="font-bold"
              >
                {uni.name}
              </text>
            </g>
          ))}
        </svg>
      </motion.div>
    </section>
  );
}

// --- 7. Join Multiverse Section ---
// A simple, stylized contact form.
function JoinMultiverse() {
  const [submitted, setSubmitted] = useState(false);

  const handleSubmit = (e) => {
    e.preventDefault();
    setSubmitted(true);
  };

  return (
    <section className="py-20 px-4 bg-gray-900/50">
      <motion.div
        className="max-w-2xl mx-auto text-center"
        variants={fadeIn}
        initial="hidden"
        whileInView="visible"
        viewport={{ once: true, amount: 0.5 }}
      >
        <h2 className="text-4xl md:text-5xl font-black mb-4 uppercase">
          Join the Spider-Society
        </h2>
        <p className="text-lg text-gray-400 mb-8">
          Got what it takes to protect the multiverse? Send us your signal.
        </p>

        {submitted ? (
          <div className="text-2xl font-bold text-cyan-400 p-8 bg-gray-800 rounded-lg">
            Signal Received. We'll be in touch... maybe.
          </div>
        ) : (
          <form onSubmit={handleSubmit} className="space-y-6">
            <FormInput
              icon={<User />}
              type="text"
              placeholder="Your Alias (e.g. Spider-Cat)"
              id="name"
            />
            <FormInput
              icon={<Mail />}
              type="email"
              placeholder="Your Universe's Email"
              id="email"
            />
            <FormInput
              icon={<MessageSquare />}
              type="textarea"
              placeholder="Your Anomaly Report..."
              id="message"
            />
            <motion.button
              type="submit"
              className="w-full text-lg font-bold p-4 rounded-lg bg-gradient-to-r from-red-500 to-pink-600 text-white uppercase tracking-wider"
              whileHover={{
                scale: 1.03,
                boxShadow: '0 0 15px #FF0000',
              }}
              whileTap={{ scale: 0.98 }}
            >
              Send Signal
              <ArrowRight className="inline-block ml-2" />
            </motion.button>
          </form>
        )}
      </motion.div>
    </section>
  );
}

// Helper component for styled form inputs
function FormInput({ icon, type, placeholder, id }) {
  const neonFocus =
    'focus:ring-2 focus:ring-red-500 focus:border-red-500';
  const baseClasses =
    'w-full bg-gray-800 border-2 border-gray-700 rounded-lg p-4 pl-12 text-white placeholder-gray-500 transition-all duration-300 outline-none';

  return (
    <div className="relative">
      <div className="absolute left-4 top-1/2 -translate-y-1/2 text-gray-500">
        {icon}
      </div>
      {type === 'textarea' ? (
        <textarea
          id={id}
          placeholder={placeholder}
          rows="5"
          required
          className={`${baseClasses} ${neonFocus} resize-none`}
        ></textarea>
      ) : (
        <input
          id={id}
          type={type}
          placeholder={placeholder}
          required
          className={`${baseClasses} ${neonFocus}`}
        />
      )}
    </div>
  );
}
