# MATLAB-CODE-ODE-1D-Parameter-Sweep
% 1D SYMBOLIC ODE, PARAMETER SWEEP 
% প্রথম ডিগ্রি ডেরিভেটিভ ফাংশনঃ dy/dt = -a*y,  y(0)=1   for a in {1,2,3}
% এখানে a-এর মান বদলে (1, 2, 3) আলাদা গ্রাফ বানানো হবে।

function ODE_First_Degree_Parameter_Sweep()
    % ধাপ ১ঃ সিম্বল ডিফাইন। 
    syms t a y(t)    % এখানে t আর a প্যারামিটার কিন্তু y(t) ফাংশন।

    % ধাপ ২ঃ ডেরিভাটিভ ফাংশনটি প্যারামিটারের সাহায্যে লিখা।
    ode  = diff(y,t) == -a*y;

    % ধাপ ৩ঃ ফাংশনটি সলভ করা।  
    ic   = y(0) == 1;
    ySol(t) = dsolve(ode, ic);   % symbolic solution: exp(-a*t)

    % ধাপ ৪ঃ যেকোনো ইনপুট নিতে পারো, তবে যত গুলো ভ্যালু নিবা তত গুলোই বক্র রেখা পাবা। যেমন
    % A = [1 2 3];
    A = input('Enter the values of A with array []: ');

    % ধাপ ৫ঃ এইসব ইনপুট ভ্যালুর জন্য একটা গ্রাফের পেপার তৈরি করো।
    figure('Name','1D ODE: symbolic sweep'); 
    hold on; grid on; box on; 

    % ধাপ ৬ঃ প্যারামিটারের লুপ বানিয়ে গ্রাফে ততবার বসানো।
    for k = 1:numel(A)
        yk = subs(ySol, a, A(k));              % yk is a symfun in t
        fplot(yk, [0 5], 'LineWidth', 1.5);
        legends{k} = sprintf('a = %g', A(k));  % legends মানে লেখচিত্র গুলোকে একটিমাত্র গ্রাফের সাহায্যে প্রকাশ করা।
    end 

    % ধাপ ৫ঃ গ্রাফের নামকরণ করা     
    xlabel('t'); ylabel('y(t)'); 
    title('dy/dt = -a y,  y(0)=1 (symbolic)');
    legend(legends, 'Location','northeast');    
end



% কিছু ব্যাসিক সিনট্যাক্সঃ
% sprintf: এরা ভ্যারিয়েবলকে সুন্দরভাবে টেক্সে বসায়। যেমনঃ str = sprintf('a = %g',A(k)) এর আউটপুট হবে str = 'a = Enter the values of A with array []: ' '
% legends{}: এটা একটা লিস্ট যা অ্যারের সেল বলা যায়। যেমনঃ legends{1} = 'alpha=1'; legends{2} = 'alpha=2'; পরে legend(legends) করলে সব স্ট্রিং লিজেন্ডে দেখাবে।
% fplot: এটাও প্লটের মতোই তবে এটা symbolic ফাংশন এর জন্য ব্যবহৃত হয়।
% subs: এরা ভ্যালু রিপ্লেস করতে উস্তাদ। যেমনঃ syms a,x; f=a*x; subs(f,a,এখানে যে মান বসাবো সেটাই তখন a এর মান হয়ে যাবে) 
% box on: গ্রাফের চারপাশে বক্স বা বর্ডার তৈরি করে গ্রাফটাকে সুন্দর দেখায়। box off দিলে আবার বর্ডার চলে যাবে।


%OUTPUT:
% ODE_First_Degree_Parameter_Sweep 
% Enter the values of A with array []: [0.5 1 1.5 2 2.5 3 3.5 4] 
% ODE_First_Degree_Parameter_Sweep 

% Enter the values of A with array []: [0.5 1 1.5 2 2.5 3 3.5 4] 
