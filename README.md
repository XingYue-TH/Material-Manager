<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>物资智能管理系统 (海外项目专用版)</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- 引入 Babel 用于解析 JSX (修复版本: 锁定为 7.21.4 以解决 targets 报错) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.21.4/babel.min.js"></script>
    
    <style>
        .scrollbar-hide::-webkit-scrollbar { display: none; }
        .scrollbar-hide { -ms-overflow-style: none; scrollbar-width: none; }
        body { background-color: #f8fafc; }
        .animate-spin { animation: spin 1s linear infinite; }
        @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        /* 简单的柱状图动画 */
        .bar-height { transition: height 0.5s ease-out; }
    </style>
</head>
<body>
    <div id="root"></div>

    <!-- 关键修复：data-presets="react" 且使用 Babel 7.21.4 -->
    <script type="text/babel" data-type="module" data-presets="react">
        import React, { useState, useEffect, useRef, useMemo } from 'https://esm.sh/react@18.2.0';
        import { createRoot } from 'https://esm.sh/react-dom@18.2.0/client';
        import { 
            Search, Plus, Package, Truck, Trash2, Image as ImageIcon, X, Save, 
            FileSpreadsheet, MinusCircle, AlertCircle, History, ArrowRight, 
            ClipboardList, CalendarClock, ClipboardCheck, AlertTriangle, 
            Download, Edit, Bell, Ship, Anchor, Tag, Filter, Settings, PlusCircle,
            ArrowUpDown, ArrowUp, ArrowDown, Upload, Cloud, CloudOff, Wifi,
            MoreHorizontal, CheckCircle2, BoxSelect, RefreshCcw, TrendingDown,
            BarChart3, PieChart, Calendar, ChevronLeft, ChevronRight, FileText,
            Clock
        } from 'https://esm.sh/lucide-react@0.469.0?deps=react@18.2.0';

        import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js';
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from 'https://www.gstatic.com/firebasejs/10.8.0/firebase-auth.js';
        import { 
            getFirestore, collection, doc, addDoc, updateDoc, deleteDoc, 
            onSnapshot, setDoc, getDoc, query, orderBy 
        } from 'https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js';

        // ==================================================================================
        // ★★★ 请在此处填入您的 FIREBASE 配置 (实现多人在线同步的关键) ★★★
        // ==================================================================================
        
        const manualConfig = {
            apiKey: "AIzaSyDV7H4gmM8qh5smmev_js3yJV0l0tnPf54",
            authDomain: "material-manager-100.firebaseapp.com",
            projectId: "material-manager-100",
            storageBucket: "material-manager-100.firebasestorage.app",
            messagingSenderId: "771756506398",
            appId: "1:771756506398:web:bac4ea2f60926afd24dd0f"
        };

        // ==================================================================================

        const firebaseConfig = (manualConfig.apiKey) 
            ? manualConfig 
            : (typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null);

        let db = null;
        let auth = null;
        let appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        let isFirebaseAvailable = false;

        try {
            if (firebaseConfig && firebaseConfig.apiKey) {
                const app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);
                isFirebaseAvailable = true;
            }
        } catch (e) {
            console.error("Firebase 初始化失败:", e);
        }

        // === 统计组件 (优化版：月视图按周显示) ===
        const StatsView = ({ materials, onClose }) => {
            const [selectedMaterialId, setSelectedMaterialId] = useState(materials.length > 0 ? materials[0].id : null);
            const [viewMode, setViewMode] = useState('year'); // 'month' (按周看) or 'year' (按月看)
            const [currentDate, setCurrentDate] = useState(new Date());

            const selectedMaterial = materials.find(m => m.id === selectedMaterialId);

            // 切换时间
            const navigateDate = (direction) => {
                const newDate = new Date(currentDate);
                if (viewMode === 'month') {
                    newDate.setMonth(newDate.getMonth() + direction);
                } else {
                    newDate.setFullYear(newDate.getFullYear() + direction);
                }
                setCurrentDate(newDate);
            };

            // 计算图表数据
            const chartData = useMemo(() => {
                if (!selectedMaterial || !selectedMaterial.logs) return [];

                // 筛选消耗类日志
                const consumptionLogs = selectedMaterial.logs.filter(log => 
                    log.type === 'consumption' || log.type === 'outbound'
                );

                const data = [];
                const year = currentDate.getFullYear();
                const month = currentDate.getMonth(); // 0-11

                if (viewMode === 'month') {
                    // 月度视图：按周归纳 (1-5周)
                    for (let w = 1; w <= 5; w++) {
                        data.push({ label: `第${w}周`, value: 0, sortKey: w });
                    }

                    // 填充数据
                    consumptionLogs.forEach(log => {
                        const logDate = new Date(log.date.replace(/-/g, '/')); 
                        if (logDate.getFullYear() === year && logDate.getMonth() === month) {
                            const day = logDate.getDate();
                            // 简单计算周：(日期-1)/7 + 1
                            const weekIndex = Math.floor((day - 1) / 7); 
                            // 确保不超过第5周
                            const safeIndex = Math.min(weekIndex, 4);
                            
                            if (data[safeIndex]) {
                                data[safeIndex].value += Number(log.amount);
                            }
                        }
                    });

                } else {
                    // 年度视图：显示每个月 (1月 - 12月)
                    for (let m = 1; m <= 12; m++) {
                        data.push({ label: `${m}月`, value: 0, sortKey: m });
                    }

                    consumptionLogs.forEach(log => {
                        const logDate = new Date(log.date.replace(/-/g, '/'));
                        if (logDate.getFullYear() === year) {
                            const m = logDate.getMonth();
                            if (data[m]) {
                                data[m].value += Number(log.amount);
                            }
                        }
                    });
                }

                return data;
            }, [selectedMaterial, viewMode, currentDate]);

            // 计算统计摘要
            const totalConsumption = chartData.reduce((acc, curr) => acc + curr.value, 0);
            const avgConsumption = chartData.length > 0 ? (totalConsumption / chartData.filter(d => d.value > 0).length || 1).toFixed(1) : 0;
            const maxValue = Math.max(...chartData.map(d => d.value), 1);

            return (
                <div className="bg-white rounded-xl shadow-lg border border-slate-200 flex flex-col h-full overflow-hidden animate-in fade-in zoom-in-95 duration-200 absolute inset-0 z-20 m-4 md:m-8">
                    <div className="p-4 border-b border-slate-100 flex justify-between items-center bg-slate-50">
                        <div className="flex items-center gap-2">
                            <div className="p-2 bg-purple-100 text-purple-600 rounded-lg">
                                <BarChart3 className="w-5 h-5" />
                            </div>
                            <div>
                                <h2 className="font-bold text-slate-800">物资消耗分析</h2>
                                <p className="text-xs text-slate-400">车间物资周期消耗报表</p>
                            </div>
                        </div>
                        <button onClick={onClose} className="p-2 hover:bg-slate-200 rounded-full text-slate-500">
                            <X className="w-6 h-6" />
                        </button>
                    </div>

                    <div className="flex flex-col md:flex-row h-full overflow-hidden">
                        {/* 左侧：物资选择列表 */}
                        <div className="w-full md:w-1/4 border-r border-slate-100 overflow-y-auto bg-slate-50/50 p-2">
                            <div className="text-xs font-bold text-slate-400 px-2 py-2 uppercase">选择物资</div>
                            {materials.map(m => (
                                <button
                                    key={m.id}
                                    onClick={() => setSelectedMaterialId(m.id)}
                                    className={`w-full text-left p-3 rounded-lg text-sm flex items-center gap-3 transition-colors mb-1 ${selectedMaterialId === m.id ? 'bg-white shadow-sm border border-purple-200 text-purple-700' : 'hover:bg-slate-100 text-slate-600 border border-transparent'}`}
                                >
                                    {m.image ? (
                                        <img src={m.image} className="w-8 h-8 rounded object-cover bg-slate-200" />
                                    ) : (
                                        <div className="w-8 h-8 rounded bg-slate-200 flex items-center justify-center text-slate-400"><ImageIcon className="w-4 h-4" /></div>
                                    )}
                                    <div className="flex-1 truncate">
                                        <div className="font-bold truncate">{m.name}</div>
                                        <div className="text-xs opacity-70">库存: {m.stockQuantity} {m.unit}</div>
                                    </div>
                                </button>
                            ))}
                        </div>

                        {/* 右侧：图表区域 */}
                        <div className="flex-1 p-4 md:p-8 flex flex-col overflow-y-auto">
                            {selectedMaterial ? (
                                <>
                                    <div className="flex flex-col md:flex-row justify-between items-start md:items-center mb-6 gap-4">
                                        <div>
                                            <h3 className="text-xl font-bold text-slate-800 flex items-center gap-2">
                                                {selectedMaterial.name} 
                                            </h3>
                                            <p className="text-sm text-slate-500 mt-1">
                                                本期消耗总计: <span className="text-red-500 font-bold">{totalConsumption}</span> {selectedMaterial.unit}
                                                <span className="mx-2">|</span>
                                                单次平均: {avgConsumption}
                                            </p>
                                        </div>
                                        
                                        <div className="flex items-center gap-4 bg-white border border-slate-200 p-1.5 rounded-xl shadow-sm">
                                            {/* 视图切换 */}
                                            <div className="flex bg-slate-100 rounded-lg p-1">
                                                <button 
                                                    onClick={() => setViewMode('month')} 
                                                    className={`px-3 py-1.5 text-xs font-bold rounded-md transition-all ${viewMode === 'month' ? 'bg-white text-purple-600 shadow-sm' : 'text-slate-500'}`}
                                                >
                                                    月视图 (按周)
                                                </button>
                                                <button 
                                                    onClick={() => setViewMode('year')} 
                                                    className={`px-3 py-1.5 text-xs font-bold rounded-md transition-all ${viewMode === 'year' ? 'bg-white text-purple-600 shadow-sm' : 'text-slate-500'}`}
                                                >
                                                    年视图 (按月)
                                                </button>
                                            </div>

                                            {/* 时间导航 */}
                                            <div className="flex items-center gap-2 border-l border-slate-100 pl-4">
                                                <button onClick={() => navigateDate(-1)} className="p-1 hover:bg-slate-100 rounded-full text-slate-500">
                                                    <ChevronLeft className="w-5 h-5" />
                                                </button>
                                                <span className="text-sm font-bold text-slate-700 w-24 text-center">
                                                    {viewMode === 'month' 
                                                        ? `${currentDate.getFullYear()}年 ${currentDate.getMonth() + 1}月` 
                                                        : `${currentDate.getFullYear()}年`}
                                                </span>
                                                <button onClick={() => navigateDate(1)} className="p-1 hover:bg-slate-100 rounded-full text-slate-500">
                                                    <ChevronRight className="w-5 h-5" />
                                                </button>
                                            </div>
                                        </div>
                                    </div>

                                    {/* 图表容器 */}
                                    <div className="flex-1 min-h-[300px] bg-slate-50 rounded-2xl border border-slate-100 p-6 relative flex items-end justify-start gap-3 overflow-x-auto pb-8">
                                        {/* Y轴刻度示意 */}
                                        <div className="absolute left-0 top-0 bottom-8 w-px bg-slate-200 z-0"></div>
                                        
                                        {chartData.map((d, i) => (
                                            <div key={i} className="flex flex-col items-center gap-2 flex-1 min-w-[32px] group relative h-full justify-end z-10">
                                                {/* 柱子 */}
                                                <div className="w-full h-full flex flex-col justify-end items-center relative">
                                                    {d.value > 0 && (
                                                        <div className="text-[10px] font-bold text-slate-600 mb-1 opacity-0 group-hover:opacity-100 transition-opacity absolute -top-5">
                                                            {d.value}
                                                        </div>
                                                    )}
                                                    <div 
                                                        className={`w-full max-w-[40px] rounded-t-md transition-all relative bar-height group-hover:shadow-lg ${d.value > 0 ? 'bg-purple-500 group-hover:bg-purple-600' : 'bg-slate-200/50 h-[2px]'}`}
                                                        style={{ height: d.value > 0 ? `${(d.value / maxValue) * 90}%` : '4px' }}
                                                    >
                                                    </div>
                                                </div>
                                                {/* X轴标签 */}
                                                <div className="text-[10px] text-slate-400 font-medium text-center truncate w-full absolute -bottom-6">
                                                    {d.label}
                                                </div>
                                            </div>
                                        ))}
                                    </div>
                                    <div className="text-center text-[10px] text-slate-400 mt-2">
                                        {viewMode === 'month' ? '日期 (按周划分)' : '月份 (月)'}
                                    </div>
                                    
                                    {/* 近期日志摘要 */}
                                    <div className="mt-6">
                                        <h4 className="font-bold text-sm text-slate-700 mb-3 flex items-center gap-2">
                                            <ClipboardList className="w-4 h-4 text-slate-400" />
                                            {viewMode === 'month' ? `${currentDate.getMonth()+1}月` : `${currentDate.getFullYear()}年`} 消耗明细
                                        </h4>
                                        <div className="bg-white border border-slate-200 rounded-lg overflow-hidden max-h-48 overflow-y-auto">
                                            {(selectedMaterial.logs || [])
                                                .filter(l => (l.type === 'consumption' || l.type === 'outbound') && new Date(l.date).getFullYear() === currentDate.getFullYear() && (viewMode === 'year' || new Date(l.date).getMonth() === currentDate.getMonth()))
                                                .map(log => (
                                                <div key={log.id} className="p-3 border-b border-slate-100 last:border-0 flex justify-between items-center text-sm hover:bg-slate-50">
                                                    <div>
                                                        <div className="text-slate-800 font-medium">{log.note || '无备注'}</div>
                                                        <div className="text-xs text-slate-400">{log.date}</div>
                                                    </div>
                                                    <div className="font-bold text-red-500">-{log.amount} {selectedMaterial.unit}</div>
                                                </div>
                                            ))}
                                            {(!selectedMaterial.logs || selectedMaterial.logs.filter(l => (l.type === 'consumption' || l.type === 'outbound') && new Date(l.date).getFullYear() === currentDate.getFullYear()).length === 0) && (
                                                <div className="p-4 text-center text-xs text-slate-400">该时段暂无详细记录</div>
                                            )}
                                        </div>
                                    </div>
                                </>
                            ) : (
                                <div className="h-full flex items-center justify-center text-slate-400">
                                    请从左侧选择一个物资查看统计
                                </div>
                            )}
                        </div>
                    </div>
                </div>
            );
        };

        const MaterialManager = () => {
            // 获取当前日期 + 6个月的函数 (YYYY-MM-DD)
            const getFutureDate = (months = 6) => {
                const d = new Date();
                d.setMonth(d.getMonth() + months);
                return d.toISOString().split('T')[0];
            };

            const formatTime = (date = new Date()) => {
                return date.toLocaleString('zh-CN', {
                    year: 'numeric',
                    month: '2-digit',
                    day: '2-digit',
                    hour: '2-digit',
                    minute: '2-digit'
                });
            };

            const [user, setUser] = useState(null);
            const [materials, setMaterials] = useState([]);
            const [categories, setCategories] = useState(['主材', '辅材', '设备', '劳保', '其他']);
            const [view, setView] = useState('list'); // 'list', 'add', 'stats'
            const [searchTerm, setSearchTerm] = useState('');
            const [selectedCategory, setSelectedCategory] = useState('全部'); 
            const [isReorderMode, setIsReorderMode] = useState(false);
            const [isLoading, setIsLoading] = useState(true);
            const [isOnline, setIsOnline] = useState(isFirebaseAvailable);

            const [showCategoryManager, setShowCategoryManager] = useState(false);
            const [showReportModal, setShowReportModal] = useState(false); // 报表弹窗
            const [reportStartDate, setReportStartDate] = useState(() => {
                const date = new Date();
                date.setDate(1);
                return date.toISOString().split('T')[0];
            });
            const [reportEndDate, setReportEndDate] = useState(() => {
                return new Date().toISOString().split('T')[0];
            });

            const [isCategoryReorderMode, setIsCategoryReorderMode] = useState(false);
            const [newCategoryName, setNewCategoryName] = useState('');
            const [categoryToDelete, setCategoryToDelete] = useState(null);
            const [categoryError, setCategoryError] = useState('');
            const [detailsItem, setDetailsItem] = useState(null);
            const [isEditing, setIsEditing] = useState(false);
            const [editForm, setEditForm] = useState({});
            const [itemToDelete, setItemToDelete] = useState(null);

            // 业务操作状态
            const [actionType, setActionType] = useState(null);
            const [actionQty, setActionQty] = useState('');
            const [actionNote, setActionNote] = useState('');
            const [actionError, setActionError] = useState('');
            const [correctionStock, setCorrectionStock] = useState(''); 
            const [selectedStatus, setSelectedStatus] = useState('');
            const [selectedBatch, setSelectedBatch] = useState(null); 
            // 新增：操作日期状态
            const [actionDate, setActionDate] = useState('');
            const [actionETA, setActionETA] = useState(''); // 新增：预计到货时间

            const [newMaterial, setNewMaterial] = useState({
                name: '', materialCode: '', category: '', stockQuantity: '', 
                procurementQuantity: '', minStock: '10', unit: '个', image: null
            });

            const PROCUREMENT_STAGES = ['已下单', '供应商备货', '运输中', '到港', '清关中', '待入库'];

            // 数据迁移与标准化
            const normalizeMaterial = (item) => {
                let batches = item.procurementBatches || [];
                if (batches.length === 0 && (Number(item.procurementQuantity) > 0)) {
                    batches = [{
                        id: 'legacy_' + Date.now(),
                        quantity: Number(item.procurementQuantity),
                        status: item.procurementStatus || '已下单',
                        date: item.date || formatTime(),
                        eta: '' // 旧数据没有 ETA
                    }];
                }
                return {
                    ...item,
                    procurementBatches: batches,
                    procurementQuantity: batches.reduce((sum, b) => sum + Number(b.quantity), 0)
                };
            };

            useEffect(() => {
                if (!isFirebaseAvailable) {
                    const localMaterials = localStorage.getItem('materialData');
                    const localCats = localStorage.getItem('materialCategories');
                    if (localMaterials) {
                        const parsed = JSON.parse(localMaterials);
                        setMaterials(parsed.map(normalizeMaterial));
                    }
                    if (localCats) setCategories(JSON.parse(localCats));
                    setIsLoading(false);
                    return;
                }

                const initAuth = async () => {
                    try {
                        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                            try {
                                await signInWithCustomToken(auth, __initial_auth_token);
                            } catch (e) {
                                await signInAnonymously(auth);
                            }
                        } else {
                            await signInAnonymously(auth);
                        }
                    } catch (error) {
                        setIsLoading(false);
                    }
                };
                initAuth();
                const unsubscribe = onAuthStateChanged(auth, (u) => {
                    setUser(u);
                    if (!u) setIsLoading(false);
                });
                return () => unsubscribe();
            }, []);

            useEffect(() => {
                if (!user || !db) return;

                const materialsRef = collection(db, 'artifacts', appId, 'public', 'data', 'materials');
                const unsubscribeMaterials = onSnapshot(materialsRef, (snapshot) => {
                    const loadedMaterials = snapshot.docs.map(doc => {
                        const data = doc.data();
                        return normalizeMaterial({ id: doc.id, ...data });
                    });
                    loadedMaterials.sort((a, b) => (b.sortOrder || 0) - (a.sortOrder || 0));
                    setMaterials(loadedMaterials);
                    setIsLoading(false);
                }, (error) => {
                    setIsLoading(false);
                });

                const settingsRef = doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'categories');
                const unsubscribeCategories = onSnapshot(settingsRef, (docSnap) => {
                    if (docSnap.exists()) {
                        setCategories(docSnap.data().list || []);
                    } else {
                        setDoc(settingsRef, { list: ['主材', '辅材', '设备', '劳保', '其他'] });
                    }
                }, (error) => {
                     console.error("Categories Sync Error:", error);
                });

                return () => {
                    unsubscribeMaterials();
                    unsubscribeCategories();
                };
            }, [user]);

            useEffect(() => {
                if (!isFirebaseAvailable) {
                    localStorage.setItem('materialData', JSON.stringify(materials));
                    localStorage.setItem('materialCategories', JSON.stringify(categories));
                }
            }, [materials, categories]);

            useEffect(() => {
                if (!newMaterial.category && categories.length > 0) {
                    setNewMaterial(prev => ({ ...prev, category: categories[0] }));
                }
            }, [categories]);

            const handleImageUpload = (e, setter, currentData) => {
                const file = e.target.files[0];
                if (file) {
                    const reader = new FileReader();
                    reader.onloadend = () => {
                        setter({ ...currentData, image: reader.result });
                    };
                    reader.readAsDataURL(file);
                }
            };

            const handleAddMaterial = async () => {
                if (!newMaterial.name) return;
                
                const stock = Number(newMaterial.stockQuantity) || 0;
                const procurement = Number(newMaterial.procurementQuantity) || 0;
                const minStock = Number(newMaterial.minStock) || 0;

                const newItemLogs = [{ 
                    id: Date.now(), type: 'init', amount: stock, 
                    date: formatTime(), note: '初始录入' 
                }];

                let initialBatches = [];
                if (procurement > 0) {
                    initialBatches.push({
                        id: Date.now().toString(),
                        quantity: procurement,
                        status: '已下单',
                        date: formatTime(),
                        eta: getFutureDate(6) // 默认 6 个月后到货
                    });
                }

                const newItem = {
                    name: newMaterial.name,
                    materialCode: newMaterial.materialCode,
                    category: newMaterial.category || categories[0],
                    stockQuantity: stock,
                    procurementBatches: initialBatches,
                    procurementQuantity: procurement, 
                    minStock: minStock,
                    unit: newMaterial.unit,
                    image: newMaterial.image,
                    date: new Date().toISOString().split('T')[0],
                    logs: newItemLogs,
                    sortOrder: Date.now()
                };

                const resetAndShow = () => {
                    setView('list');
                    setSelectedCategory('全部');
                    setSearchTerm('');
                    setNewMaterial({ name: '', materialCode: '', category: categories[0], stockQuantity: '', procurementQuantity: '', minStock: '10', unit: '个', image: null });
                    window.scrollTo(0, 0);
                };

                if (isFirebaseAvailable && db) {
                    try {
                        await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'materials'), newItem);
                        resetAndShow();
                    } catch (e) {
                        alert("添加失败: " + e.message);
                    }
                } else {
                    setMaterials([ { ...newItem, id: Date.now().toString() }, ...materials ]);
                    resetAndShow();
                }
            };

            const updateMaterialData = async (updatedItem) => {
                updatedItem.procurementQuantity = updatedItem.procurementBatches.reduce((acc, b) => acc + Number(b.quantity), 0);

                if (isFirebaseAvailable && db) {
                    try {
                        const itemRef = doc(db, 'artifacts', appId, 'public', 'data', 'materials', updatedItem.id);
                        await updateDoc(itemRef, updatedItem);
                    } catch (e) {
                        console.error("Update failed", e);
                    }
                } else {
                    setMaterials(materials.map(m => m.id === updatedItem.id ? updatedItem : m));
                }
                
                if (detailsItem && detailsItem.id === updatedItem.id) {
                    setDetailsItem(updatedItem);
                }
            };

            const handleSaveEdit = () => {
                if (!editForm.name) return;
                const updatedItem = {
                    ...detailsItem,
                    name: editForm.name,
                    materialCode: editForm.materialCode,
                    category: editForm.category,
                    unit: editForm.unit,
                    minStock: Number(editForm.minStock),
                    image: editForm.image
                };
                updateMaterialData(updatedItem);
                setIsEditing(false);
            };

            // 删除采购批次
            const handleDeleteBatch = (batchId) => {
                if (!confirm('确认删除此采购批次吗？')) return;
                
                const batch = detailsItem.procurementBatches.find(b => b.id === batchId);
                const updatedBatches = detailsItem.procurementBatches.filter(b => b.id !== batchId);
                
                const updatedItem = {
                    ...detailsItem,
                    procurementBatches: updatedBatches,
                    logs: [{
                        id: Date.now(),
                        type: 'adjustment',
                        amount: 0,
                        date: formatTime(),
                        note: `删除采购批次: ${batch.quantity} (${batch.status})`
                    }, ...(detailsItem.logs || [])]
                };
                
                updateMaterialData(updatedItem);
            };

            const confirmDelete = async () => {
                if (itemToDelete) {
                    if (isFirebaseAvailable && db) {
                        await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'materials', itemToDelete));
                    } else {
                        setMaterials(materials.filter(m => m.id !== itemToDelete));
                    }
                    if (detailsItem && detailsItem.id === itemToDelete) setDetailsItem(null);
                    setItemToDelete(null);
                }
            };

            const updateCategories = async (newCats) => {
                if (isFirebaseAvailable && db) {
                    const settingsRef = doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'categories');
                    await setDoc(settingsRef, { list: newCats });
                } else {
                    setCategories(newCats);
                }
            };

            const handleAddCategory = () => {
                const trimmed = newCategoryName.trim();
                if (trimmed) {
                    if (!categories.includes(trimmed)) {
                        updateCategories([...categories, trimmed]);
                        setNewCategoryName('');
                        setCategoryError('');
                    } else {
                        setCategoryError("该分类已存在");
                        setTimeout(() => setCategoryError(''), 2000);
                    }
                }
            };

            const requestDeleteCategory = (cat) => {
                if (categories.length <= 1) {
                    setCategoryError("至少需要保留一个分类");
                    setTimeout(() => setCategoryError(''), 2000);
                    return;
                }
                setCategoryToDelete(cat);
            };

            const confirmDeleteCategory = () => {
                if (categoryToDelete) {
                    const newCats = categories.filter(c => c !== categoryToDelete);
                    updateCategories(newCats);
                    if (selectedCategory === categoryToDelete) setSelectedCategory('全部');
                    setCategoryToDelete(null);
                }
            };

            const handleMoveCategory = (index, direction) => {
                const newCategories = [...categories];
                const targetIndex = direction === 'up' ? index - 1 : index + 1;
                if (targetIndex >= 0 && targetIndex < newCategories.length) {
                    const temp = newCategories[index];
                    newCategories[index] = newCategories[targetIndex];
                    newCategories[targetIndex] = temp;
                    updateCategories(newCategories);
                }
            };

            // 打开新增批次弹窗
            const startAddBatch = () => {
                setActionType('add_batch');
                setActionQty('');
                setActionNote('');
                setActionError('');
                setActionDate(new Date().toISOString().split('T')[0]); 
                setActionETA(getFutureDate(6)); // 默认 6 个月后
            };

            // 打开更新批次状态弹窗
            const startUpdateBatchStatus = (batch) => {
                setSelectedBatch(batch);
                setActionType('update_batch_status');
                setSelectedStatus(batch.status);
                setActionETA(batch.eta || getFutureDate(6)); // 预填现有 ETA，如果没有则默认
                setActionNote('');
                setActionError('');
                setActionDate(new Date().toISOString().split('T')[0]); // 操作日期默认今天
            };

            // 打开到货接收弹窗
            const startReceiveBatch = (batch) => {
                setSelectedBatch(batch);
                setActionType('receive_batch');
                setActionQty(batch.quantity); 
                setActionNote('');
                setActionError('');
                setActionDate(new Date().toISOString().split('T')[0]); 
            };

            // 打开更新库存（周期追踪）弹窗
            const startUpdateStock = () => {
                setActionType('update_stock');
                setCorrectionStock(detailsItem.stockQuantity); // 预填当前库存
                setActionNote('');
                setActionError('');
                setActionDate(new Date().toISOString().split('T')[0]); // 默认今天
            };

            // 导出报表逻辑
            const handleExportReport = () => {
                const bom = '\uFEFF';
                const headers = "物料号,物资名称,分类,单位,统计开始日期,统计结束日期,期间入库量(含到货),期间消耗量(含调整)\n";
                
                const start = new Date(reportStartDate);
                start.setHours(0,0,0,0);
                const end = new Date(reportEndDate);
                end.setHours(23,59,59,999);

                const rows = materials.map(m => {
                    let inQty = 0;
                    let outQty = 0;

                    if (m.logs) {
                        m.logs.forEach(log => {
                            const logDate = new Date(log.date.replace(/-/g, '/')); 
                            if (logDate >= start && logDate <= end) {
                                const amount = Number(log.amount) || 0;
                                if (log.type === 'arrive' || (log.type === 'adjustment' && amount > 0) || log.type === 'init') {
                                    inQty += amount;
                                } 
                                else if (log.type === 'consumption' || log.type === 'outbound' || (log.type === 'adjustment' && amount < 0)) {
                                    outQty += Math.abs(amount);
                                }
                            }
                        });
                    }

                    return `${m.materialCode},${m.name},${m.category},${m.unit},${reportStartDate},${reportEndDate},${inQty},${outQty}`;
                }).join("\n");

                const csvContent = bom + headers + rows;
                const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
                const url = URL.createObjectURL(blob);
                const link = document.createElement("a");
                link.href = url;
                link.setAttribute("download", `物资消耗报表_${reportStartDate}_至_${reportEndDate}.csv`);
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                setShowReportModal(false);
            };

            const handleTransaction = () => {
                let updatedItem = { ...detailsItem };
                let updatedBatches = [...(updatedItem.procurementBatches || [])];
                let logType = '';
                let logDesc = '';
                let changeAmount = 0; 
                
                const logDate = actionDate 
                    ? `${actionDate.replace(/-/g, '/')} ${new Date().toTimeString().slice(0,5)}` 
                    : formatTime();

                // === 1. 更新库存 (周期消耗/调整) ===
                if (actionType === 'update_stock') {
                    const newStock = Number(correctionStock);
                    if (newStock < 0) { setActionError('数量不能为负'); return; }

                    const diff = updatedItem.stockQuantity - newStock; 
                    
                    if (diff > 0) {
                        logType = 'consumption'; 
                        logDesc = `周期消耗结算`;
                        changeAmount = diff; 
                    } else if (diff < 0) {
                        logType = 'adjustment';
                        logDesc = `库存调整/增加`;
                        changeAmount = -diff; 
                    } else {
                         logType = 'check';
                         logDesc = `库存核对无变动`;
                         changeAmount = 0;
                    }
                    updatedItem.stockQuantity = newStock;
                }
                // === 2. 新增采购批次 ===
                else if (actionType === 'add_batch') {
                    const qty = Number(actionQty);
                    if (!qty || qty <= 0) { setActionError('数量无效'); return; }
                    
                    const newBatch = {
                        id: Date.now().toString(),
                        quantity: qty,
                        status: '已下单',
                        date: logDate,
                        eta: actionETA || getFutureDate(6) // 使用自动计算的6个月后，或用户选择的
                    };
                    updatedBatches.push(newBatch);
                    logType = 'procure'; 
                    logDesc = `发起新采购批次`;
                    if (actionETA) logDesc += ` (ETA: ${actionETA})`;
                    changeAmount = qty;
                } 
                // === 3. 更新批次状态 & ETA ===
                else if (actionType === 'update_batch_status') {
                    if (!selectedStatus) { setActionError('请选择状态'); return; }
                    
                    updatedBatches = updatedBatches.map(b => 
                        b.id === selectedBatch.id ? { ...b, status: selectedStatus, eta: actionETA } : b
                    );
                    logType = 'status_update';
                    logDesc = `批次状态更新: ${selectedStatus}`;
                    if (actionETA && actionETA !== selectedBatch.eta) logDesc += ` (ETA变更: ${actionETA})`;
                }
                // === 4. 批次到货 ===
                else if (actionType === 'receive_batch') {
                    const qty = Number(actionQty);
                    if (!qty || qty <= 0) { setActionError('数量无效'); return; }
                    if (qty > selectedBatch.quantity) { setActionError(`不能超过批次剩余数量 (${selectedBatch.quantity})`); return; }

                    updatedItem.stockQuantity = Number(updatedItem.stockQuantity) + qty;

                    if (qty === Number(selectedBatch.quantity)) {
                        updatedBatches = updatedBatches.filter(b => b.id !== selectedBatch.id);
                    } else {
                        updatedBatches = updatedBatches.map(b => 
                            b.id === selectedBatch.id ? { ...b, quantity: b.quantity - qty } : b
                        );
                    }

                    logType = 'arrive';
                    logDesc = `采购到货 (来自批次 ${selectedBatch.date.split(' ')[0]})`;
                    changeAmount = qty;
                }

                const newLog = {
                    id: Date.now(),
                    type: logType,
                    amount: changeAmount,
                    date: logDate, 
                    note: actionNote ? `${logDesc} (${actionNote})` : logDesc
                };
                
                updatedItem.procurementBatches = updatedBatches;
                updatedItem.logs = [newLog, ...(updatedItem.logs || [])];
                
                updateMaterialData(updatedItem);
                
                setActionType(null); setActionQty(''); setActionNote(''); setActionError(''); setSelectedBatch(null);
            };

            const handleMove = async (id, direction) => {
                const currentIndex = materials.findIndex(m => m.id === id);
                if (currentIndex === -1) return;
                
                const targetIndex = direction === 'up' ? currentIndex - 1 : currentIndex + 1;
                if (targetIndex < 0 || targetIndex >= materials.length) return;

                const currentItem = materials[currentIndex];
                const targetItem = materials[targetIndex];

                const currentOrder = currentItem.sortOrder || 0;
                const targetOrder = targetItem.sortOrder || 0;

                const newCurrentItem = { ...currentItem, sortOrder: targetOrder };
                const newTargetItem = { ...targetItem, sortOrder: currentOrder };

                const newMaterials = [...materials];
                newMaterials[currentIndex] = newTargetItem;
                newMaterials[targetIndex] = newCurrentItem;
                setMaterials(newMaterials);

                if (isFirebaseAvailable && db) {
                    await updateMaterialData(newCurrentItem);
                    await updateMaterialData(newTargetItem);
                }
            };

            const exportToCSV = () => {
                const bom = '\uFEFF';
                const headers = "物料号,物资名称,分类,单位,现有库存,安全库存线,采购中总数,最后操作时间\n";
                const rows = materials.map(m => 
                    `${m.materialCode},${m.name},${m.category},${m.unit},${m.stockQuantity},${m.minStock},${m.procurementQuantity},${m.date}`
                ).join("\n");
                const blob = new Blob([bom + headers + rows], { type: 'text/csv;charset=utf-8;' });
                const link = document.createElement("a");
                link.href = URL.createObjectURL(blob);
                link.download = `物资库存_${new Date().toISOString().split('T')[0]}.csv`;
                link.click();
            };

            const filteredMaterials = materials.filter(m => {
                const matchesSearch = m.name.toLowerCase().includes(searchTerm.toLowerCase()) || 
                                    m.materialCode.toLowerCase().includes(searchTerm.toLowerCase());
                const matchesCategory = selectedCategory === '全部' || m.category === selectedCategory;
                return matchesSearch && matchesCategory;
            });

            // 获取最近一笔采购的 ETA
            const getLatestETA = (item) => {
                if (!item.procurementBatches || item.procurementBatches.length === 0) return null;
                const batchWithETA = item.procurementBatches.find(b => b.eta);
                return batchWithETA ? batchWithETA.eta : null;
            };

            const stats = {
                totalTypes: materials.length,
                lowStockCount: materials.filter(m => (Number(m.stockQuantity) || 0) < (Number(m.minStock) || 0)).length,
                hasProcurementCount: materials.filter(m => (Number(m.procurementQuantity) || 0) > 0).length,
            };

            const getCategoryColor = (category) => {
                const colors = ['bg-blue-100 text-blue-700', 'bg-cyan-100 text-cyan-700', 'bg-purple-100 text-purple-700', 'bg-orange-100 text-orange-700', 'bg-emerald-100 text-emerald-700'];
                return colors[(category || '').length % colors.length];
            };

            const getLogIcon = (type) => {
                switch(type) {
                    case 'init': return <Plus className="w-4 h-4 text-slate-400" />;
                    case 'consumption': return <TrendingDown className="w-4 h-4 text-red-500" />; 
                    case 'outbound': return <MinusCircle className="w-4 h-4 text-blue-500" />; 
                    case 'procure': return <Truck className="w-4 h-4 text-amber-500" />;
                    case 'arrive': return <Package className="w-4 h-4 text-emerald-500" />;
                    case 'adjustment': return <ClipboardCheck className="w-4 h-4 text-purple-500" />;
                    case 'check': return <CheckCircle2 className="w-4 h-4 text-slate-400" />; 
                    case 'status_update': return <Ship className="w-4 h-4 text-indigo-500" />;
                    default: return <History className="w-4 h-4 text-slate-400" />;
                }
            };

            const getLogStyle = (type) => {
                switch(type) {
                    case 'consumption': return 'text-red-600 font-bold'; 
                    case 'outbound': return 'text-blue-600 font-bold';
                    case 'procure': return 'text-amber-600 font-bold';
                    case 'arrive': return 'text-emerald-600 font-bold';
                    case 'adjustment': return 'text-purple-600 font-bold';
                    case 'status_update': return 'text-indigo-600 font-bold';
                    case 'check': return 'text-slate-500 font-medium';
                    default: return 'text-slate-600';
                }
            };

            const getProcurementSummary = (item) => {
                if (!item.procurementBatches || item.procurementBatches.length === 0) return null;
                const statuses = [...new Set(item.procurementBatches.map(b => b.status))];
                const count = item.procurementBatches.length;
                if (count === 1) return statuses[0];
                return `${count}批次: ${statuses.join(', ')}`;
            };

            if (isLoading) {
                return (
                    <div className="min-h-screen flex flex-col items-center justify-center bg-slate-50 text-slate-500">
                        <div className="w-8 h-8 border-4 border-blue-600 border-t-transparent rounded-full animate-spin mb-4"></div>
                        <p>正在同步云端数据...</p>
                    </div>
                );
            }

            return (
                <div className="min-h-screen bg-slate-50 text-slate-800 font-sans relative">
                    <div className="bg-blue-600 p-4 shadow-lg text-white sticky top-0 z-10">
                        <div className="max-w-5xl mx-auto flex flex-col md:flex-row justify-between items-center gap-4">
                            <div className="flex items-center gap-2">
                                <FileSpreadsheet className="w-6 h-6" />
                                <h1 className="text-xl font-bold">物资智能管理表</h1>
                                {isFirebaseAvailable ? (
                                    <span className="flex items-center gap-1 text-[10px] bg-green-500/20 px-2 py-0.5 rounded-full border border-green-400/30">
                                        <Wifi className="w-3 h-3" /> 在线
                                    </span>
                                ) : (
                                    <span className="flex items-center gap-1 text-[10px] bg-orange-500/20 px-2 py-0.5 rounded-full border border-orange-400/30" title="未配置 Firebase">
                                        <CloudOff className="w-3 h-3" /> 离线
                                    </span>
                                )}
                            </div>
                            <div className="flex gap-2 overflow-x-auto w-full md:w-auto pb-1 md:pb-0">
                                <button onClick={() => setView('stats')} className={`px-3 py-2 rounded-full font-medium flex items-center gap-1 text-xs border whitespace-nowrap ${view === 'stats' ? 'bg-purple-600 text-white border-purple-600' : 'bg-blue-500 text-white border-blue-400 hover:bg-blue-400'}`}>
                                    <BarChart3 className="w-4 h-4" /> 统计
                                </button>
                                <button onClick={() => setShowReportModal(true)} className="bg-indigo-500 text-white px-3 py-2 rounded-full font-medium flex items-center gap-1 text-xs border border-indigo-400 whitespace-nowrap hover:bg-indigo-400">
                                    <FileText className="w-4 h-4" /> 报表
                                </button>
                                <button onClick={() => setIsReorderMode(!isReorderMode)} className={`px-3 py-2 rounded-full font-medium flex items-center gap-1 text-xs border whitespace-nowrap ${isReorderMode ? 'bg-amber-400 text-amber-900 border-amber-300' : 'bg-blue-500 text-white border-blue-400'}`}>
                                    <ArrowUpDown className="w-4 h-4" /> {isReorderMode ? '完成' : '排序'}
                                </button>
                                <button onClick={exportToCSV} className="bg-blue-500 text-white px-3 py-2 rounded-full font-medium flex items-center gap-1 text-xs border border-blue-400 whitespace-nowrap hover:bg-blue-400">
                                    <Download className="w-4 h-4" /> 导出
                                </button>
                                <button onClick={() => setView('add')} className="bg-white text-blue-600 px-4 py-2 rounded-full font-medium flex items-center gap-1 text-xs whitespace-nowrap shadow-sm hover:bg-blue-50">
                                    <Plus className="w-4 h-4" /> 新增
                                </button>
                            </div>
                        </div>
                    </div>

                    <div className="max-w-5xl mx-auto p-4 space-y-6">
                        {view === 'stats' && <StatsView materials={materials} onClose={() => setView('list')} />}
                        
                        {view === 'list' && (
                            <div className="grid grid-cols-3 gap-3 md:gap-4 mb-6">
                                <div className="bg-white p-3 md:p-4 rounded-xl shadow-sm border border-slate-100 flex flex-col items-center justify-center">
                                    <span className="text-slate-500 text-xs mb-1">物资种类</span>
                                    <span className="text-xl md:text-2xl font-bold text-slate-800">{stats.totalTypes}</span>
                                </div>
                                <div className={`p-3 md:p-4 rounded-xl shadow-sm border flex flex-col items-center justify-center ${stats.lowStockCount > 0 ? 'bg-red-50 border-red-100' : 'bg-white border-slate-100'}`}>
                                    <span className={`text-xs mb-1 font-medium flex items-center gap-1 ${stats.lowStockCount > 0 ? 'text-red-600' : 'text-slate-500'}`}>
                                        <AlertTriangle className="w-3 h-3" /> <span className="hidden md:inline">库存</span>预警
                                    </span>
                                    <span className={`text-xl md:text-2xl font-bold ${stats.lowStockCount > 0 ? 'text-red-600' : 'text-slate-800'}`}>{stats.lowStockCount}</span>
                                </div>
                                <div className="bg-white p-3 md:p-4 rounded-xl shadow-sm border border-slate-100 flex flex-col items-center justify-center">
                                    <span className="text-amber-600 text-xs mb-1 font-medium flex items-center gap-1">
                                        <Truck className="w-3 h-3" /> <span className="hidden md:inline">在途</span>种类
                                    </span>
                                    <span className="text-xl md:text-2xl font-bold text-amber-600">{stats.hasProcurementCount}</span>
                                </div>
                            </div>
                        )}

                        {view === 'list' ? (
                            <>
                                <div className="flex flex-col md:flex-row gap-4 mb-4">
                                    <div className="flex items-center gap-2 overflow-x-auto pb-2 md:pb-0 scrollbar-hide w-full">
                                        <button onClick={() => setSelectedCategory('全部')} className={`px-3 py-1.5 rounded-full text-xs font-medium whitespace-nowrap border transition-colors ${selectedCategory === '全部' ? 'bg-slate-800 text-white border-slate-800' : 'bg-white text-slate-600 border-slate-200'}`}>全部</button>
                                        {categories.map(cat => (
                                            <button key={cat} onClick={() => setSelectedCategory(cat)} className={`px-3 py-1.5 rounded-full text-xs font-medium whitespace-nowrap border transition-colors ${selectedCategory === cat ? 'bg-blue-600 text-white border-blue-600' : 'bg-white text-slate-600 border-slate-200'}`}>{cat}</button>
                                        ))}
                                        <button onClick={() => setShowCategoryManager(true)} className="p-1.5 rounded-full bg-white border border-slate-200 text-slate-500 hover:text-blue-600"><Settings className="w-4 h-4" /></button>
                                    </div>
                                    <div className="relative w-full md:w-64 shrink-0">
                                        <input type="text" placeholder="搜索物资..." className="w-full pl-9 pr-4 py-2 rounded-lg border border-slate-200 text-sm focus:ring-2 focus:ring-blue-500 outline-none" value={searchTerm} onChange={(e) => setSearchTerm(e.target.value)} />
                                        <Search className="absolute left-3 top-2.5 w-4 h-4 text-slate-400" />
                                    </div>
                                </div>

                                <div className="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
                                    <div className="overflow-x-auto">
                                        <table className="w-full text-left border-collapse">
                                            <thead>
                                                <tr className="bg-slate-50 border-b border-slate-200 text-xs uppercase text-slate-500">
                                                    <th className="p-4 text-center w-20">图片</th>
                                                    <th className="p-4">物资详情</th>
                                                    <th className="p-4">库存状态</th>
                                                    <th className="p-4 text-right">操作</th>
                                                </tr>
                                            </thead>
                                            <tbody className="divide-y divide-slate-100">
                                                {filteredMaterials.map((item, index) => {
                                                    const isLowStock = item.stockQuantity < item.minStock;
                                                    const hasProcurement = item.procurementQuantity > 0;
                                                    const eta = getLatestETA(item);
                                                    const procSummary = getProcurementSummary(item);
                                                    
                                                    // 预警逻辑分级
                                                    // 红色: 缺货且没买
                                                    const isCritical = isLowStock && !hasProcurement;
                                                    // 黄色: 缺货但已买
                                                    const isWarning = isLowStock && hasProcurement;

                                                    return (
                                                        <tr key={item.id} className="hover:bg-slate-50 transition-colors group">
                                                            <td className="p-3 text-center align-top relative">
                                                                {isReorderMode && (
                                                                    <div className="absolute left-0 top-0 bottom-0 right-0 bg-white/80 z-10 flex flex-col justify-center items-center gap-1">
                                                                        <button onClick={() => handleMove(item.id, 'up')} disabled={index === 0} className="p-1 hover:bg-blue-100 rounded text-blue-600 disabled:opacity-20"><ArrowUp className="w-4 h-4" /></button>
                                                                        <button onClick={() => handleMove(item.id, 'down')} disabled={index === filteredMaterials.length - 1} className="p-1 hover:bg-blue-100 rounded text-blue-600 disabled:opacity-20"><ArrowDown className="w-4 h-4" /></button>
                                                                    </div>
                                                                )}
                                                                {item.image ? (
                                                                    <img src={item.image} alt={item.name} className="w-12 h-12 rounded-lg object-cover border border-slate-200 mx-auto" />
                                                                ) : (
                                                                    <div className="w-12 h-12 rounded-lg bg-slate-100 flex items-center justify-center mx-auto text-slate-400"><ImageIcon className="w-6 h-6" /></div>
                                                                )}
                                                            </td>
                                                            <td className="p-4 align-top">
                                                                <div className="flex flex-col gap-1">
                                                                    <div className="font-bold text-slate-800 flex items-center gap-2">
                                                                        {item.name}
                                                                        {isCritical && <span className="text-[10px] px-1.5 py-0.5 rounded bg-red-100 text-red-600 font-bold animate-pulse">严重缺货</span>}
                                                                        {isWarning && <span className="text-[10px] px-1.5 py-0.5 rounded bg-amber-100 text-amber-600 font-bold">补货中</span>}
                                                                    </div>
                                                                    <div className="flex flex-wrap gap-2">
                                                                        <span className={`text-[10px] px-2 py-0.5 rounded-full font-medium ${getCategoryColor(item.category)}`}>{item.category}</span>
                                                                        {item.materialCode && <span className="text-xs text-slate-400 font-mono bg-slate-50 px-1 rounded">{item.materialCode}</span>}
                                                                    </div>
                                                                    <div className="text-xs text-slate-400">单位: {item.unit} · 线: {item.minStock}</div>
                                                                </div>
                                                            </td>
                                                            <td className="p-4 align-top">
                                                                <div className="flex flex-col gap-2">
                                                                    <div className={`flex justify-between px-3 py-1.5 rounded-lg border max-w-[180px] ${isCritical ? 'bg-red-50 border-red-100 text-red-700' : isWarning ? 'bg-amber-50 border-amber-100 text-amber-700' : 'bg-emerald-50 border-emerald-100 text-emerald-700'}`}>
                                                                        <span className="text-xs font-medium flex items-center gap-1"><Package className="w-3 h-3" /> 现货</span>
                                                                        <span className="font-bold">{item.stockQuantity}</span>
                                                                    </div>
                                                                    {hasProcurement && (
                                                                        <div className="flex flex-col bg-blue-50 px-3 py-1.5 rounded-lg border border-blue-100 max-w-[180px] text-blue-700">
                                                                            <div className="flex justify-between w-full">
                                                                                <span className="text-xs font-medium flex items-center gap-1"><Truck className="w-3 h-3" /> 在途</span>
                                                                                <span className="font-bold">{item.procurementQuantity}</span>
                                                                            </div>
                                                                            <div className="flex flex-col gap-0.5 mt-1 border-t border-blue-200 pt-1">
                                                                                {eta && <div className="text-[10px] font-bold flex items-center gap-1"><CalendarClock className="w-3 h-3"/> 预计 {eta} 到</div>}
                                                                                {procSummary && <div className="text-[10px] opacity-80 truncate" title={procSummary}>{procSummary}</div>}
                                                                            </div>
                                                                        </div>
                                                                    )}
                                                                </div>
                                                            </td>
                                                            <td className="p-4 text-right align-middle">
                                                                <button onClick={() => { setDetailsItem(item); setActionType(null); setIsEditing(false); }} className="inline-flex items-center gap-1 px-3 py-2 rounded-lg bg-slate-100 text-slate-600 hover:bg-blue-50 hover:text-blue-600 transition-colors text-sm font-medium">
                                                                    <ClipboardList className="w-4 h-4" /> <span className="hidden md:inline">管理</span>
                                                                </button>
                                                            </td>
                                                        </tr>
                                                    );
                                                })}
                                                {filteredMaterials.length === 0 && (
                                                    <tr><td colSpan="4" className="p-8 text-center text-slate-400">没有找到相关物资</td></tr>
                                                )}
                                            </tbody>
                                        </table>
                                    </div>
                                </div>
                            </>
                        ) : (
                            <div className="bg-white rounded-xl shadow-lg border border-slate-200 p-6 max-w-lg mx-auto">
                                <div className="flex justify-between items-center mb-6">
                                    <h2 className="font-bold text-lg text-slate-800">录入新物资</h2>
                                    <button onClick={() => setView('list')}><X className="w-6 h-6 text-slate-400" /></button>
                                </div>
                                <div className="space-y-4">
                                    <label className="flex flex-col items-center justify-center w-full h-32 border-2 border-dashed rounded-lg cursor-pointer bg-slate-50 hover:bg-slate-100">
                                        {newMaterial.image ? <img src={newMaterial.image} className="h-full object-contain" /> : <div className="text-center text-slate-400"><ImageIcon className="w-8 h-8 mx-auto mb-2"/><span className="text-xs">上传图片</span></div>}
                                        <input type="file" className="hidden" accept="image/*" onChange={(e) => handleImageUpload(e, setNewMaterial, newMaterial)} />
                                    </label>
                                    <input type="text" className="w-full p-3 border rounded-lg" placeholder="物资名称 (如: C30混凝土)" value={newMaterial.name} onChange={e => setNewMaterial({...newMaterial, name: e.target.value})} />
                                    <div className="flex gap-2 overflow-x-auto pb-2">{categories.map(cat => <button key={cat} onClick={() => setNewMaterial({...newMaterial, category: cat})} className={`px-3 py-1 rounded-full text-xs border ${newMaterial.category === cat ? 'bg-blue-600 text-white' : 'bg-white'}`}>{cat}</button>)}</div>
                                    <div className="grid grid-cols-2 gap-4">
                                        <input type="text" className="p-3 border rounded-lg" placeholder="物料号 (选填)" value={newMaterial.materialCode} onChange={e => setNewMaterial({...newMaterial, materialCode: e.target.value})} />
                                        <input type="text" className="p-3 border rounded-lg" placeholder="单位 (如: 吨)" value={newMaterial.unit} onChange={e => setNewMaterial({...newMaterial, unit: e.target.value})} />
                                    </div>
                                    <div className="grid grid-cols-2 gap-4">
                                        <div className="p-3 bg-emerald-50 rounded-lg border border-emerald-100"><label className="text-xs text-emerald-800 font-bold block mb-1">初始库存</label><input type="number" className="w-full bg-white p-2 rounded border border-emerald-200" value={newMaterial.stockQuantity} onChange={e => setNewMaterial({...newMaterial, stockQuantity: e.target.value})} /></div>
                                        <div className="p-3 bg-amber-50 rounded-lg border border-amber-100"><label className="text-xs text-amber-800 font-bold block mb-1">初始采购</label><input type="number" className="w-full bg-white p-2 rounded border border-amber-200" value={newMaterial.procurementQuantity} onChange={e => setNewMaterial({...newMaterial, procurementQuantity: e.target.value})} /></div>
                                    </div>
                                    <input type="number" className="w-full p-3 border rounded-lg" placeholder="安全库存预警线 (默认 10)" value={newMaterial.minStock} onChange={e => setNewMaterial({...newMaterial, minStock: e.target.value})} />
                                    
                                    {/* 修复：将默认 ETA 逻辑移到 handleAddMaterial 内部，这里只在有采购量时显示提示或输入框 */}
                                    {Number(newMaterial.procurementQuantity) > 0 && (
                                         <div className="text-xs text-slate-400 bg-slate-50 p-2 rounded flex items-center gap-1">
                                             <Clock className="w-3 h-3" /> 系统将自动设置预计到货时间为 6 个月后
                                         </div>
                                    )}

                                    <button onClick={handleAddMaterial} className="w-full bg-blue-600 text-white py-3 rounded-xl font-bold mt-2">保存并录入</button>
                                </div>
                            </div>
                        )}
                    </div>

                    {detailsItem && (
                        <div className="fixed inset-0 bg-black/60 flex items-center justify-center z-50 p-4">
                            <div className="bg-white rounded-2xl w-full max-w-2xl h-[90vh] flex flex-col overflow-hidden">
                                <div className="p-4 border-b bg-slate-50 flex justify-between items-center">
                                    <div className="flex items-center gap-3">
                                        {detailsItem.image && <img src={detailsItem.image} className="w-10 h-10 rounded object-cover" />}
                                        <div>
                                            <h3 className="font-bold">{isEditing ? '编辑模式' : detailsItem.name}</h3>
                                            {!isEditing && <div className="text-xs text-slate-500">{detailsItem.materialCode} | {detailsItem.category}</div>}
                                        </div>
                                    </div>
                                    <div className="flex gap-2">
                                        {!isEditing && <button onClick={() => { setEditForm({...detailsItem}); setIsEditing(true); }} className="p-2 hover:bg-slate-200 rounded-full"><Edit className="w-4 h-4" /></button>}
                                        <button onClick={() => setDetailsItem(null)}><X className="w-6 h-6 text-slate-400" /></button>
                                    </div>
                                </div>
                                <div className="flex-1 overflow-y-auto p-0 md:flex">
                                    {isEditing ? (
                                        <div className="p-6 w-full space-y-4">
                                            {/* 新增图片上传功能 */}
                                            <div>
                                                <label className="block text-xs font-bold text-slate-500 mb-1">物资照片</label>
                                                <label className="flex flex-col items-center justify-center w-full h-32 border-2 border-dashed rounded-lg cursor-pointer bg-slate-50 hover:bg-slate-100 relative overflow-hidden group">
                                                    {editForm.image ? (
                                                        <>
                                                            <img src={editForm.image} alt="Preview" className="h-full object-contain p-2" />
                                                            <div className="absolute inset-0 bg-black/40 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity">
                                                                <span className="text-white text-xs font-medium">点击更换</span>
                                                            </div>
                                                        </>
                                                    ) : (
                                                        <div className="flex flex-col items-center justify-center pt-5 pb-6">
                                                            <ImageIcon className="w-6 h-6 text-slate-400 mb-1" />
                                                            <p className="text-xs text-slate-500">点击上传/补充图片</p>
                                                        </div>
                                                    )}
                                                    <input 
                                                        type="file" 
                                                        className="hidden" 
                                                        accept="image/*" 
                                                        onChange={(e) => handleImageUpload(e, setEditForm, editForm)} 
                                                    />
                                                </label>
                                            </div>

                                            <input className="w-full p-2 border rounded" value={editForm.name} onChange={e => setEditForm({...editForm, name: e.target.value})} placeholder="名称" />
                                            <input className="w-full p-2 border rounded" value={editForm.materialCode} onChange={e => setEditForm({...editForm, materialCode: e.target.value})} placeholder="物料号" />
                                            <div className="flex gap-2 flex-wrap">{categories.map(cat => <button key={cat} onClick={() => setEditForm({...editForm, category: cat})} className={`px-2 py-1 text-xs border rounded ${editForm.category === cat ? 'bg-blue-600 text-white' : ''}`}>{cat}</button>)}</div>
                                            <input className="w-full p-2 border rounded" value={editForm.unit} onChange={e => setEditForm({...editForm, unit: e.target.value})} placeholder="单位" />
                                            <input className="w-full p-2 border rounded" value={editForm.minStock} onChange={e => setEditForm({...editForm, minStock: e.target.value})} placeholder="预警线" />
                                            <div className="flex gap-2 mt-4"><button onClick={() => setIsEditing(false)} className="flex-1 py-2 border rounded">取消</button><button onClick={handleSaveEdit} className="flex-1 py-2 bg-blue-600 text-white rounded">保存</button></div>
                                        </div>
                                    ) : (
                                        <>
                                            <div className="md:w-5/12 p-5 border-r border-slate-100 bg-slate-50/30 flex flex-col gap-4 overflow-y-auto">
                                                <div className="grid grid-cols-2 gap-2 text-center shrink-0">
                                                    <div className="p-3 bg-white rounded border border-emerald-100"><div className="text-xs text-emerald-600">现货</div><div className="text-xl font-bold">{detailsItem.stockQuantity}</div></div>
                                                    <div className="p-3 bg-white rounded border border-amber-100"><div className="text-xs text-amber-600">在途</div><div className="text-xl font-bold">{detailsItem.procurementQuantity}</div></div>
                                                </div>

                                                {/* 采购批次管理区域 */}
                                                <div className="bg-white rounded-lg border border-slate-200 overflow-hidden">
                                                    <div className="p-3 bg-slate-50 border-b border-slate-100 flex justify-between items-center">
                                                        <span className="text-xs font-bold text-slate-700">进行中的采购</span>
                                                        <button onClick={startAddBatch} className="p-1 hover:bg-slate-200 rounded text-blue-600"><PlusCircle className="w-4 h-4" /></button>
                                                    </div>
                                                    <div className="max-h-48 overflow-y-auto">
                                                        {detailsItem.procurementBatches && detailsItem.procurementBatches.length > 0 ? (
                                                            detailsItem.procurementBatches.map(batch => (
                                                                <div key={batch.id} className="p-3 border-b border-slate-50 last:border-0 hover:bg-slate-50 relative group">
                                                                    <div className="absolute right-2 top-2 opacity-0 group-hover:opacity-100 transition-opacity">
                                                                         <button 
                                                                            onClick={(e) => { e.stopPropagation(); handleDeleteBatch(batch.id); }}
                                                                            className="p-1 text-slate-400 hover:text-red-500 hover:bg-red-50 rounded"
                                                                            title="删除此批次"
                                                                        >
                                                                            <Trash2 className="w-3 h-3" />
                                                                        </button>
                                                                    </div>
                                                                    <div className="flex justify-between items-start mb-1 pr-6">
                                                                        <span className="text-xs font-medium text-slate-800">{batch.quantity} {detailsItem.unit}</span>
                                                                        <span className="text-[10px] px-1.5 py-0.5 bg-blue-50 text-blue-600 rounded">{batch.status}</span>
                                                                    </div>
                                                                    <div className="flex justify-between items-center">
                                                                        <div className="flex flex-col">
                                                                            <span className="text-[10px] text-slate-400">下单: {batch.date.split(' ')[0]}</span>
                                                                            {batch.eta && <span className="text-[10px] font-bold text-indigo-500">ETA: {batch.eta}</span>}
                                                                        </div>
                                                                        <div className="flex gap-1">
                                                                            <button onClick={() => startUpdateBatchStatus(batch)} title="更新状态" className="p-1 hover:bg-indigo-100 text-indigo-600 rounded"><Truck className="w-3 h-3" /></button>
                                                                            <button onClick={() => startReceiveBatch(batch)} title="收货" className="p-1 hover:bg-emerald-100 text-emerald-600 rounded"><BoxSelect className="w-3 h-3" /></button>
                                                                        </div>
                                                                    </div>
                                                                </div>
                                                            ))
                                                        ) : (
                                                            <div className="p-4 text-center text-xs text-slate-400">无进行中的采购</div>
                                                        )}
                                                    </div>
                                                </div>

                                                {!actionType ? (
                                                    <div className="space-y-2">
                                                        {/* 关键修改：移除“办理出库”按钮，替换为“更新现有库存” */}
                                                        <button onClick={startUpdateStock} className="w-full p-3 bg-white border border-blue-200 rounded-lg flex items-center gap-3 hover:border-blue-400 hover:bg-blue-50 group transition-all">
                                                            <div className="p-2 bg-blue-100 text-blue-600 rounded-full group-hover:bg-blue-200"><RefreshCcw className="w-5 h-5" /></div> 
                                                            <div className="text-left">
                                                                <div className="font-bold text-sm text-slate-700">更新现有库存</div>
                                                                <div className="text-xs text-slate-400">录入盘点数据，自动计算消耗</div>
                                                            </div>
                                                        </button>

                                                        <button onClick={() => requestDelete(detailsItem.id)} className="w-full p-2 mt-4 text-red-400 hover:text-red-600 text-xs border border-dashed border-red-200 rounded text-center">删除此物资</button>
                                                    </div>
                                                ) : (
                                                    <div className="bg-white p-4 rounded-xl shadow-sm border animate-in zoom-in-95 duration-200">
                                                        <div className="flex justify-between mb-4">
                                                            <span className="font-bold text-sm">
                                                                {actionType==='update_stock'?'更新库存':
                                                                 actionType==='add_batch'?'新增采购':
                                                                 actionType==='update_batch_status'?'更新进度':
                                                                 actionType==='receive_batch'?'收货入库':
                                                                 '操作'}
                                                            </span>
                                                            <button onClick={() => { setActionType(null); setActionError(''); }}><X className="w-4 h-4" /></button>
                                                        </div>
                                                        <div className="space-y-3">
                                                            {/* 在新增采购或更新库存时，显示日期选择 */}
                                                            {(actionType === 'add_batch' || actionType === 'update_stock') && (
                                                                <div className="space-y-1">
                                                                    <label className="text-xs font-bold text-slate-500">业务日期 (选填, 默认今天)</label>
                                                                    <input 
                                                                        type="date" 
                                                                        className="w-full p-2 border rounded text-sm text-slate-600"
                                                                        value={actionDate}
                                                                        onChange={e => setActionDate(e.target.value)}
                                                                    />
                                                                </div>
                                                            )}
                                                            
                                                            {/* 新增：ETA 输入框 */}
                                                            {(actionType === 'add_batch' || actionType === 'update_batch_status') && (
                                                                <div className="space-y-1">
                                                                    <label className="text-xs font-bold text-slate-500">预计到货日期 (ETA)</label>
                                                                    <input 
                                                                        type="date" 
                                                                        className="w-full p-2 border rounded text-sm text-slate-600"
                                                                        value={actionETA}
                                                                        onChange={e => setActionETA(e.target.value)}
                                                                    />
                                                                    <div className="text-[10px] text-slate-400">默认为当前日期 + 6个月</div>
                                                                </div>
                                                            )}

                                                            {actionType === 'update_batch_status' ? (
                                                                <div className="grid grid-cols-2 gap-2">{PROCUREMENT_STAGES.map(s => <button key={s} onClick={() => setSelectedStatus(s)} className={`p-2 text-xs border rounded ${selectedStatus===s?'bg-indigo-50 border-indigo-500 text-indigo-700':''}`}>{s}</button>)}</div>
                                                            ) : actionType === 'update_stock' ? (
                                                                <div className="space-y-2">
                                                                    <div className="text-xs font-bold text-slate-700">仓库当前实际库存</div>
                                                                    <div className="flex items-center gap-2">
                                                                         <input type="number" className="w-full border p-2 rounded text-lg font-bold text-blue-600" value={correctionStock} onChange={e=>setCorrectionStock(e.target.value)} autoFocus />
                                                                         <span className="text-sm text-slate-500">{detailsItem.unit}</span>
                                                                    </div>
                                                                    <div className="text-xs text-slate-400 bg-slate-50 p-2 rounded">
                                                                        系统将自动对比原库存 ({detailsItem.stockQuantity})，计算出本期消耗量或增加量。
                                                                    </div>
                                                                </div>
                                                            ) : (
                                                                <div>
                                                                    <div className="text-xs mb-1">数量</div>
                                                                    <input type="number" autoFocus className="w-full p-2 border rounded" value={actionQty} onChange={e=>setActionQty(e.target.value)} />
                                                                    {actionType === 'receive_batch' && <div className="text-[10px] text-slate-400 mt-1">批次剩余: {selectedBatch?.quantity}</div>}
                                                                </div>
                                                            )}
                                                            
                                                            {(actionType !== 'update_batch_status') && 
                                                                <input className="w-full p-2 border rounded text-xs" placeholder={actionType === 'update_stock' ? "异常原因/备注..." : "备注..."} value={actionNote} onChange={e=>setActionNote(e.target.value)} />
                                                            }
                                                            
                                                            {actionError && <div className="text-xs text-red-500">{actionError}</div>}
                                                            <button onClick={handleTransaction} className="w-full py-2 bg-blue-600 text-white rounded font-bold text-sm">确认</button>
                                                        </div>
                                                    </div>
                                                )}
                                            </div>
                                            <div className="md:w-7/12 p-5 bg-white overflow-y-auto h-full">
                                                <h4 className="font-bold mb-4 text-sm flex items-center gap-2"><CalendarClock className="w-4 h-4"/> 操作日志</h4>
                                                <div className="space-y-4 pl-2 border-l border-slate-100">
                                                    {detailsItem.logs && detailsItem.logs.map(log => (
                                                        <div key={log.id} className="relative pl-4">
                                                            <div className="absolute -left-1.5 top-1.5 w-3 h-3 bg-slate-200 rounded-full border-2 border-white"></div>
                                                            <div className="text-xs text-slate-400 mb-0.5">{log.date}</div>
                                                            <div className={`text-sm font-medium flex items-center gap-2 ${getLogStyle(log.type)}`}>
                                                                {getLogIcon(log.type)}
                                                                <span>{log.note}</span>
                                                                <span className="ml-auto font-bold">{log.type !== 'status_update' && log.amount ? (log.type==='consumption'?'-':'+') + log.amount : ''}</span>
                                                            </div>
                                                        </div>
                                                    ))}
                                                </div>
                                            </div>
                                        </>
                                    )}
                                </div>
                            </div>
                        </div>
                    )}

                    {showCategoryManager && (
                        <div className="fixed inset-0 bg-black/60 flex items-center justify-center z-50 p-4">
                            <div className="bg-white rounded-xl w-full max-w-sm p-6">
                                <div className="flex justify-between items-center mb-4">
                                    <h3 className="font-bold text-lg text-slate-800 flex items-center gap-2">
                                        <Settings className="w-5 h-5" /> 管理分类
                                    </h3>
                                    <div className="flex gap-2">
                                         <button 
                                            onClick={() => setIsCategoryReorderMode(!isCategoryReorderMode)}
                                            className={`p-1.5 rounded-lg border transition-colors ${isCategoryReorderMode ? 'bg-amber-100 text-amber-600 border-amber-200' : 'bg-white text-slate-400 border-slate-200 hover:text-blue-600'}`}
                                            title="排序分类"
                                        >
                                            <ArrowUpDown className="w-4 h-4" />
                                        </button>
                                        <button onClick={() => { setShowCategoryManager(false); setIsCategoryReorderMode(false); }} className="text-slate-400 hover:text-slate-600">
                                            <X className="w-5 h-5" />
                                        </button>
                                    </div>
                                </div>
                                
                                <div className="p-6 pt-0">
                                    {!isCategoryReorderMode && (
                                        <div className="flex gap-2 mb-4">
                                            <input 
                                                type="text" 
                                                className="flex-1 p-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none text-sm"
                                                placeholder="输入新分类名称"
                                                value={newCategoryName}
                                                onChange={e => setNewCategoryName(e.target.value)}
                                                onKeyDown={e => e.key === 'Enter' && handleAddCategory()}
                                            />
                                            <button 
                                                onClick={handleAddCategory}
                                                disabled={!newCategoryName.trim()}
                                                className="bg-blue-600 text-white px-3 rounded-lg hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed"
                                            >
                                                <PlusCircle className="w-5 h-5" />
                                            </button>
                                        </div>
                                    )}

                                    {categoryError && (
                                        <div className="mb-3 text-red-500 text-xs text-center bg-red-50 p-2 rounded">
                                            {categoryError}
                                        </div>
                                    )}

                                    <div className="space-y-2 max-h-60 overflow-y-auto pr-1">
                                        {categories.map((cat, index) => (
                                            <div key={cat} className="flex justify-between items-center p-3 bg-slate-50 rounded-lg border border-slate-100 group hover:border-slate-200 transition-colors">
                                                <div className="flex items-center gap-3">
                                                    {isCategoryReorderMode && (
                                                        <div className="flex flex-col gap-0.5">
                                                            <button 
                                                                onClick={() => handleMoveCategory(index, 'up')} 
                                                                disabled={index === 0}
                                                                className="text-slate-400 hover:text-blue-600 disabled:opacity-20"
                                                            >
                                                                <ArrowUp className="w-3 h-3" />
                                                            </button>
                                                            <button 
                                                                onClick={() => handleMoveCategory(index, 'down')} 
                                                                disabled={index === categories.length - 1}
                                                                className="text-slate-400 hover:text-blue-600 disabled:opacity-20"
                                                            >
                                                                <ArrowDown className="w-3 h-3" />
                                                            </button>
                                                        </div>
                                                    )}
                                                    <span className="font-medium text-slate-700">{cat}</span>
                                                </div>
                                                
                                                {!isCategoryReorderMode && (
                                                    <button 
                                                        onClick={() => requestDeleteCategory(cat)}
                                                        className="text-slate-400 hover:text-red-500 p-1 rounded-full hover:bg-red-50 transition-all opacity-0 group-hover:opacity-100 focus:opacity-100"
                                                        title="删除此分类"
                                                    >
                                                        <Trash2 className="w-4 h-4" />
                                                    </button>
                                                )}
                                            </div>
                                        ))}
                                    </div>
                                    
                                    <div className="mt-4 text-xs text-slate-400 text-center">
                                        提示: 删除分类不会删除该分类下的物资，<br/>这些物资将保留原有分类名称。
                                    </div>
                                </div>
                            </div>
                        </div>
                    )}

                    {(itemToDelete || categoryToDelete) && (
                        <div className="fixed inset-0 bg-black/60 flex items-center justify-center z-[60] p-4">
                            <div className="bg-white rounded-xl w-64 p-6 text-center">
                                <AlertTriangle className="w-10 h-10 text-red-500 mx-auto mb-4" />
                                <h3 className="font-bold mb-2">确认删除?</h3>
                                <p className="text-xs text-slate-500 mb-4">{itemToDelete ? '删除后无法恢复' : '该分类下的物资将保留'}</p>
                                <div className="flex gap-2">
                                    <button onClick={() => { setItemToDelete(null); setCategoryToDelete(null); }} className="flex-1 py-2 border rounded">取消</button>
                                    <button onClick={itemToDelete ? confirmDelete : confirmDeleteCategory} className="flex-1 py-2 bg-red-600 text-white rounded font-bold">删除</button>
                                </div>
                            </div>
                        </div>
                    )}

                    {/* 报表导出弹窗 */}
                    {showReportModal && (
                        <div className="fixed inset-0 bg-black/60 flex items-center justify-center z-50 p-4 animate-in fade-in duration-200">
                            <div className="bg-white rounded-xl w-full max-w-sm p-6 animate-in zoom-in-95 duration-200">
                                <div className="flex justify-between items-center mb-4">
                                    <h3 className="font-bold text-lg text-slate-800 flex items-center gap-2">
                                        <FileText className="w-5 h-5" /> 导出期间报表
                                    </h3>
                                    <button onClick={() => setShowReportModal(false)} className="text-slate-400 hover:text-slate-600">
                                        <X className="w-5 h-5" />
                                    </button>
                                </div>
                                <div className="space-y-4">
                                    <div>
                                        <label className="block text-xs font-bold text-slate-500 mb-1">开始日期</label>
                                        <input type="date" className="w-full p-2 border rounded" value={reportStartDate} onChange={e => setReportStartDate(e.target.value)} />
                                    </div>
                                    <div>
                                        <label className="block text-xs font-bold text-slate-500 mb-1">结束日期</label>
                                        <input type="date" className="w-full p-2 border rounded" value={reportEndDate} onChange={e => setReportEndDate(e.target.value)} />
                                    </div>
                                    <button onClick={handleExportReport} className="w-full py-2 bg-indigo-600 text-white rounded font-bold hover:bg-indigo-700 transition-colors">
                                        生成并下载 CSV
                                    </button>
                                </div>
                            </div>
                        </div>
                    )}
                </div>
            );
        };

        const root = createRoot(document.getElementById('root'));
        root.render(<MaterialManager />);
    </script>
</body>
</html>
