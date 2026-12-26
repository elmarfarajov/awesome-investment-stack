# Awesome Investment Stack

[![Check links](https://github.com/elmarfarajov/awesome-investment-stack/actions/workflows/links.yml/badge.svg)](https://github.com/elmarfarajov/awesome-investment-stack/actions/workflows/links.yml)

A curated, opinionated list of professional open-source tools for quantitative investing,
grouped by the stage of the investment process they serve. Every entry is actively
maintained and widely used in industry or research.

## Contents
- [Research platforms](#research-platforms)
- [Backtesting & portfolio construction](#backtesting--portfolio-construction)
- [Risk, pricing & data](#risk-pricing--data)
- [Execution & market access](#execution--market-access)
- [Forecasting & machine learning](#forecasting--machine-learning)
- [Econometrics & causal inference](#econometrics--causal-inference)
- [Market data & storage](#market-data--storage)
- [Derivatives & fixed income](#derivatives--fixed-income)
- [Portfolio analytics & performance](#portfolio-analytics--performance)
- [Systematic trading frameworks](#systematic-trading-frameworks)
- [Technical analysis](#technical-analysis)
- [Options](#options)
- [Visualisation & dashboards](#visualisation--dashboards)
- [LLM agents for finance](#llm-agents-for-finance)
- [Reinforcement learning](#reinforcement-learning)
- [Market data APIs](#market-data-apis)
- [Crypto trading](#crypto-trading)
- [Standards & infrastructure](#standards--infrastructure)

## Research platforms
| Project | Language | What it is for |
|---|---|---|
| [microsoft/qlib](https://github.com/microsoft/qlib) | Python | AI-oriented quant research platform: data, models, backtests |
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | C# / Python | Institutional-grade event-driven research and live engine |
| [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | Rust / Python | Deterministic, production-grade trading engine |

## Backtesting & portfolio construction
| Project | Language | What it is for |
|---|---|---|
| [polakowo/vectorbt](https://github.com/polakowo/vectorbt) | Python | Vectorised backtesting for large parameter sweeps |
| [kernc/backtesting.py](https://github.com/kernc/backtesting.py) | Python | Lightweight, readable strategy backtests |
| [PyPortfolio/PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt) | Python | Mean-variance, Black-Litterman, HRP optimisation |
| [dcajasn/Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) | Python | Risk-parity and advanced risk-measure optimisation |

## Risk, pricing & data
| Project | Language | What it is for |
|---|---|---|
| [lballabio/QuantLib](https://github.com/lballabio/QuantLib) | C++ | Derivatives and fixed-income pricing |
| [goldmansachs/gs-quant](https://github.com/goldmansachs/gs-quant) | Python | Goldman Sachs quant analytics toolkit |
| [ranaroussi/quantstats](https://github.com/ranaroussi/quantstats) | Python | Performance and risk tear sheets |
| [JerBouma/FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) | Python | Transparent financial-statement analysis |
| [ccxt/ccxt](https://github.com/ccxt/ccxt) | Multi | Unified API across 100+ exchanges |

## Execution & market access
| Project | Language | What it is for |
|---|---|---|
| [ib-api-reloaded/ib_async](https://github.com/ib-api-reloaded/ib_async) | Python | Interactive Brokers API, async successor to ib_insync |
| [alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py) | Python | Official Alpaca trading and market-data SDK |
| [alexgolec/schwab-py](https://github.com/alexgolec/schwab-py) | Python | Charles Schwab brokerage API client |
| [quickfix-j/quickfixj](https://github.com/quickfix-j/quickfixj) | Java | Full FIX protocol messaging engine |
| [exchange-core/exchange-core](https://github.com/exchange-core/exchange-core) | Java | Low-latency order matching engine (LMAX Disruptor) |
| [chronoxor/CppTrader](https://github.com/chronoxor/CppTrader) | C++ | Ultra-fast matching engine and order book components |
| [nkaz001/hftbacktest](https://github.com/nkaz001/hftbacktest) | Rust / Python | HFT backtesting with queue position and latency |

## Forecasting & machine learning
| Project | Language | What it is for |
|---|---|---|
| [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast) | Python | Fast ARIMA, ETS and other statistical forecasters |
| [Nixtla/neuralforecast](https://github.com/Nixtla/neuralforecast) | Python | Neural forecasting models (NHITS, TFT, ...) |
| [unit8co/darts](https://github.com/unit8co/darts) | Python | Unified API for classical and deep forecasting |
| [sktime/sktime](https://github.com/sktime/sktime) | Python | scikit-learn style time-series ML |
| [google-research/timesfm](https://github.com/google-research/timesfm) | Python | Google's time-series foundation model |
| [amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) | Python | Amazon's pretrained forecasting models |

## Econometrics & causal inference
| Project | Language | What it is for |
|---|---|---|
| [statsmodels/statsmodels](https://github.com/statsmodels/statsmodels) | Python | Regression, time-series and econometric models |
| [bashtage/arch](https://github.com/bashtage/arch) | Python | GARCH-family volatility models and unit-root tests |
| [bashtage/linearmodels](https://github.com/bashtage/linearmodels) | Python | Panel models, IV and Fama-MacBeth asset pricing |
| [py-why/EconML](https://github.com/py-why/EconML) | Python | Heterogeneous treatment effects with ML |
| [py-why/dowhy](https://github.com/py-why/dowhy) | Python | End-to-end causal inference |
| [QuantEcon/QuantEcon.py](https://github.com/QuantEcon/QuantEcon.py) | Python | Quantitative economics toolkit |

## Market data & storage
| Project | Language | What it is for |
|---|---|---|
| [man-group/ArcticDB](https://github.com/man-group/ArcticDB) | C++ / Python | Serverless DataFrame database for tick and bar data |
| [timescale/timescaledb](https://github.com/timescale/timescaledb) | C | PostgreSQL time-series extension |
| [questdb/questdb](https://github.com/questdb/questdb) | Java | High-performance time-series database |
| [databento/databento-python](https://github.com/databento/databento-python) | Python | Institutional-grade tick data client |
| [mortada/fredapi](https://github.com/mortada/fredapi) | Python | Federal Reserve FRED macro data |
| [gerrymanoim/exchange_calendars](https://github.com/gerrymanoim/exchange_calendars) | Python | Trading calendars for 50+ exchanges |

## Derivatives & fixed income
| Project | Language | What it is for |
|---|---|---|
| [attack68/rateslib](https://github.com/attack68/rateslib) | Python | Curves, swaps and bond pricing |
| [FinancePy-Org/FinancePy](https://github.com/FinancePy-Org/FinancePy) | Python | Pricing and risk for equity, FX, rates and credit |
| [tradingtechnologies/Strata](https://github.com/tradingtechnologies/Strata) | Java | OpenGamma's market-risk and pricing library |
| [OpenSourceRisk/Engine](https://github.com/OpenSourceRisk/Engine) | C++ | ORE: XVA, VaR and exposure on top of QuantLib |
| [google/tf-quant-finance](https://github.com/google/tf-quant-finance) | Python | GPU-accelerated pricing, Monte Carlo and PDEs |
| [vollib/py_vollib](https://github.com/vollib/py_vollib) | Python | Black-Scholes implied volatility and Greeks |

## Portfolio analytics & performance
| Project | Language | What it is for |
|---|---|---|
| [stefan-jansen/pyfolio-reloaded](https://github.com/stefan-jansen/pyfolio-reloaded) | Python | Portfolio performance and risk tear sheets |
| [stefan-jansen/empyrical-reloaded](https://github.com/stefan-jansen/empyrical-reloaded) | Python | Sharpe, drawdown and other risk/return metrics |
| [stefan-jansen/alphalens-reloaded](https://github.com/stefan-jansen/alphalens-reloaded) | Python | Predictive-power analysis of alpha factors |
| [pmorissette/ffn](https://github.com/pmorissette/ffn) | Python | Financial functions and performance statistics |
| [skfolio/skfolio](https://github.com/skfolio/skfolio) | Python | scikit-learn style portfolio optimisation and risk models |
| [cvxgrp/cvxportfolio](https://github.com/cvxgrp/cvxportfolio) | Python | Stanford multi-period portfolio optimisation and backtests |

## Systematic trading frameworks
| Project | Language | What it is for |
|---|---|---|
| [pst-group/pysystemtrade](https://github.com/pst-group/pysystemtrade) | Python | Rob Carver's systematic futures trading framework |
| [stefan-jansen/zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) | Python | Maintained fork of Quantopian's Zipline engine |
| [pmorissette/bt](https://github.com/pmorissette/bt) | Python | Flexible tree-based portfolio strategy backtests |
| [edtechre/pybroker](https://github.com/edtechre/pybroker) | Python | ML trading with walk-forward analysis |
| [barter-rs/barter-rs](https://github.com/barter-rs/barter-rs) | Rust | Event-driven live trading and backtesting |
| [Lumiwealth/lumibot](https://github.com/Lumiwealth/lumibot) | Python | Same code for backtesting and live trading |

## Technical analysis
| Project | Language | What it is for |
|---|---|---|
| [TA-Lib/ta-lib](https://github.com/TA-Lib/ta-lib) | C | Reference technical-analysis core library |
| [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python) | Python | Python bindings for TA-Lib |
| [ta4j/ta4j](https://github.com/ta4j/ta4j) | Java | Technical analysis for the JVM |
| [cinar/indicator](https://github.com/cinar/indicator) | Go | Indicators and backtesting in Go |
| [facioquo/stock-indicators-dotnet](https://github.com/facioquo/stock-indicators-dotnet) | C# | Indicators for .NET |

## Options
| Project | Language | What it is for |
|---|---|---|
| [ArturSepp/StochVolModels](https://github.com/ArturSepp/StochVolModels) | Python | Stochastic-volatility option pricing |
| [goldspanlabs/optopsy](https://github.com/goldspanlabs/optopsy) | Python | Options strategy research and backtests |
| [rgaveiga/optionlab](https://github.com/rgaveiga/optionlab) | Python | Evaluating multi-leg option strategies |
| [brndnmtthws/thetagang](https://github.com/brndnmtthws/thetagang) | Python | Automated options wheel on Interactive Brokers |

## Visualisation & dashboards
| Project | Language | What it is for |
|---|---|---|
| [tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts) | TypeScript | High-performance financial charts |
| [perspective-dev/perspective](https://github.com/perspective-dev/perspective) | C++ / TS | Streaming analytics grid used on trading desks |
| [plotly/dash](https://github.com/plotly/dash) | Python | Analytical web apps in pure Python |
| [bqplot/bqplot](https://github.com/bqplot/bqplot) | Python | Interactive plotting for Jupyter |
| [man-group/dtale](https://github.com/man-group/dtale) | Python | Visual exploration of pandas DataFrames |

## LLM agents for finance
| Project | Language | What it is for |
|---|---|---|
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | Python | Multi-agent LLM trading research framework |
| [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) | Python | Automated factor and model research on top of qlib |
| [AI4Finance-Foundation/FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | Python | Open-source financial LLMs |
| [AI4Finance-Foundation/FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | Python | LLM agent platform for financial analysis |
| [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | Python | Educational multi-agent investment committee |

## Reinforcement learning
| Project | Language | What it is for |
|---|---|---|
| [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) | Python | Deep RL for trading and allocation |
| [AI4Finance-Foundation/FinRL-Meta](https://github.com/AI4Finance-Foundation/FinRL-Meta) | Python | Market environments and benchmarks for FinRL |
| [AI4Finance-Foundation/ElegantRL](https://github.com/AI4Finance-Foundation/ElegantRL) | Python | Scalable RL algorithms used by FinRL |
| [tensortrade-org/tensortrade](https://github.com/tensortrade-org/tensortrade) | Python | Composable RL trading environments |

## Market data APIs
| Project | Language | What it is for |
|---|---|---|
| [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) | Python | Yahoo Finance prices and fundamentals |
| [massive-com/client-python](https://github.com/massive-com/client-python) | Python | Official Polygon.io (Massive) client |
| [Nasdaq/data-link-python](https://github.com/Nasdaq/data-link-python) | Python | Official Nasdaq Data Link (Quandl) client |
| [pydata/pandas-datareader](https://github.com/pydata/pandas-datareader) | Python | FRED, Fama-French, World Bank and more |
| [JerBouma/FinanceDatabase](https://github.com/JerBouma/FinanceDatabase) | Python | 300k+ equities, ETFs, funds and indices |
| [binance/binance-public-data](https://github.com/binance/binance-public-data) | Python | Official Binance historical data |

## Crypto trading
| Project | Language | What it is for |
|---|---|---|
| [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | Python | Most popular open-source crypto trading bot |
| [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) | Python | Market-making and arbitrage bots |
| [jesse-ai/jesse](https://github.com/jesse-ai/jesse) | Python | Crypto strategy research and live trading |
| [thrasher-corp/gocryptotrader](https://github.com/thrasher-corp/gocryptotrader) | Go | Multi-exchange crypto trading framework |

## Standards & infrastructure
| Project | Language | What it is for |
|---|---|---|
| [finos/common-domain-model](https://github.com/finos/common-domain-model) | Rosetta / Java | ISDA Common Domain Model for trade lifecycle |
| [finos/legend-engine](https://github.com/finos/legend-engine) | Java | Goldman Sachs Legend data-modelling engine |
| [cvxpy/cvxpy](https://github.com/cvxpy/cvxpy) | Python | Convex optimisation modelling language |
| [hosseinmoein/DataFrame](https://github.com/hosseinmoein/DataFrame) | C++ | High-performance C++ DataFrame for financial analysis |

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md) for inclusion criteria.

## License
List content is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
