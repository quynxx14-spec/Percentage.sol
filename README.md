# Percentage.sol
Percentage.sol
pragma solidity ^0.8.20;
contract Percentage {
    function calc(uint total, uint percent) public pure returns(uint) {
        return total * percent / 100;
    }
}
